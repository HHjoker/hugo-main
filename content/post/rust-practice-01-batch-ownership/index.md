+++
date = '2026-12-12T16:50:00+08:00'
draft = false
title = 'Rust 工程实战 01：一个数据批次如何交接'
slug = 'rust-practice-01-batch-ownership'
description = '用 C++11 和 Rust 实现扫描、解析、输出流水线，检验批次转移、原地过滤与错误统计。'
tags = ['Rust', 'C++', '所有权']
categories = ['编程技术']
+++

扫描阶段刚读完一批记录。解析阶段需要修改这批数据，输出阶段用完就丢。这里应该传引用、复制一份，还是转移所有权？这个决定会影响谁能继续访问数据，也决定了有没有必要为整个批次再分配一份内存。

## 1. 用函数签名说明谁拥有批次

只看记录数时，C++ 用 `const Batch&`，Rust 用 `&Batch`。需要接手整个批次时，两边都可以按值接收。下面的流水线先过滤负数，再把剩余记录求和。过滤直接修改已有容器，不构造第二个记录数组。

**C++11：`main.cpp`**

```cpp
#include <algorithm>
#include <cassert>
#include <cstdint>
#include <iostream>
#include <numeric>
#include <utility>
#include <vector>

struct Batch {
    std::uint64_t id;
    std::vector<int> records;

    Batch(std::uint64_t id_, std::vector<int> data)
        : id(id_), records(std::move(data)) {}

    // 禁止意外拷贝
    Batch(const Batch&) = delete;
    Batch& operator=(const Batch&) = delete;

    // 允许移动
    Batch(Batch&&) = default;
    Batch& operator=(Batch&&) = default;
};

Batch scan() {
    return Batch(1, {10, -1, 20, -2, 30});
}

Batch parse(Batch batch) {
    auto& records = batch.records;

    records.erase(
        std::remove_if(
            records.begin(),
            records.end(),
            [](int value) {
                return value < 0;
            }),
        records.end());

    return batch;
}

std::int64_t output(Batch batch) {
    return std::accumulate(
        batch.records.begin(),
        batch.records.end(),
        std::int64_t{0});
}

int main() {
    auto raw = scan();

    auto parsed = parse(std::move(raw));

    assert(parsed.records.size() == 3);

    auto sum = output(std::move(parsed));

    assert(sum == 60);

    std::cout << "sum = " << sum << '\n';
}
```

```sh
c++ -std=c++11 -O2 -Wall -Wextra main.cpp -o pipeline-cpp
./pipeline-cpp
```

这里删除了拷贝操作。把 `parse(std::move(raw))` 改成 `parse(raw)`，编译器会拒绝。反过来，转移后查询 `raw.records.size()` 仍可以编译：移动后的标准库容器有效，但状态未指定，不能把它当成原来那批数据。`std::move` 只改变表达式的值类别，真正的转移由移动构造完成。

**Rust：`src/main.rs`**

先运行 `cargo new --edition 2021 pipeline-rust && cd pipeline-rust`，用下列代码替换 `src/main.rs`。项目不需要第三方依赖。

```rust
#[derive(Debug)]
struct Batch {
    id: u64,
    records: Vec<i32>,
}

fn scan() -> Batch {
    Batch {
        id: 1,
        records: vec![10, -1, 20, -2, 30],
    }
}

fn parse(mut batch: Batch) -> Batch {
    batch.records.retain(|&value| value >= 0);
    batch
}

fn output(batch: Batch) -> i64 {
    batch.records
        .into_iter()
        .map(i64::from)
        .sum()
}

fn main() {
    let raw = scan();

    let parsed = parse(raw);

    println!("batch id = {}", parsed.id);

    assert_eq!(parsed.records.len(), 3);

    let sum = output(parsed);

    assert_eq!(sum, 60);

    println!("sum = {sum}");
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_pipeline() {
        assert_eq!(output(parse(scan())), 60);
    }

    #[test]
    fn test_empty_batch() {
        let batch = Batch {
            id: 2,
            records: vec![],
        };

        assert_eq!(output(parse(batch)), 0);
    }

    #[test]
    fn test_all_invalid() {
        let batch = Batch {
            id: 3,
            records: vec![-1, -2, -3],
        };

        assert_eq!(output(parse(batch)), 0);
    }

    #[test]
    fn test_large_values() {
        let batch = Batch {
            id: 4,
            records: vec![i32::MAX, i32::MAX],
        };

        assert_eq!(
            output(parse(batch)),
            4_294_967_294
        );
    }
}
```

```sh
cargo run
cargo test
```

两版都应输出 `sum = 60`。Rust 版还会打印批次 ID。把 `println!("{}", raw.records.len());` 加到 `parse(raw)` 之后，Rust 会报 E0382：原绑定已失去所有权。`Vec` 不是 `Copy`，因此这里没有隐式复制。在两种语言里，作用域退出时都由当时的所有者清理资源。

## 2. 实战：过滤后还能对上账吗？

把输入换成合成 CSV，按小区聚合，不使用 `clone()` 交接批次。输入保证首行为固定表头；数据行恰好两列，小区编号为无符号整数，RSRP 在 `-140..=-44` 内才接受。这是本练习的简化校验规则。

```csv
cell_id,rsrp
1001,-85
1002,-110
1003,-999
1001,-95
1002,-105
```

- `parse(RawBatch) -> ParsedBatch`：把合法记录和拒绝数都保留下来，保留批次 ID。
- `aggregate(ParsedBatch) -> Report`：按小区统计条数与总和。使用 `i64` 累加，最后再除以条数。
- 验收：1001 有 2 条，平均 −90.0 dBm；1002 有 2 条，平均 −107.5 dBm；拒绝 1 条。另测空批次、列数错误、非法数值和上下界。

## 3. 参考答案

可以把这份代码替换到同一个 Cargo 项目的 `src/main.rs`。解析阶段用字符串切片读字段，没有给每个字段分配一个新字符串；把文本转成结构化记录仍然需要一个新的 `Vec`。不要把“模块间不拷贝批次”理解成“整条流水线不分配内存”。

```rust
use std::collections::BTreeMap;

struct RawBatch {
    id: u64,
    payload: String,
}

struct ParsedBatch {
    id: u64,
    records: Vec<(u64, i32)>,
    rejected: usize,
}

struct Report {
    id: u64,
    cells: BTreeMap<u64, (u64, i64)>,
    rejected: usize,
}

fn parse_record(line: &str) -> Option<(u64, i32)> {
    let (cell, rsrp) = line.split_once(',')?;
    let cell = cell.trim().parse::<u64>().ok()?;
    let rsrp = rsrp.trim().parse::<i32>().ok()?;
    (-140..=-44).contains(&rsrp).then_some((cell, rsrp))
}

fn parse(raw: RawBatch) -> ParsedBatch {
    let mut records = Vec::new();
    let mut rejected = 0;
    for line in raw.payload.lines().skip(1) {
        match parse_record(line) {
            Some(record) => records.push(record),
            None => rejected += 1,
        }
    }
    ParsedBatch { id: raw.id, records, rejected }
}

fn aggregate(batch: ParsedBatch) -> Report {
    let mut cells = BTreeMap::new();
    for (cell, rsrp) in batch.records {
        let (count, sum) = cells.entry(cell).or_insert((0, 0));
        *count += 1;
        *sum += i64::from(rsrp);
    }
    Report { id: batch.id, cells, rejected: batch.rejected }
}

const EXAMPLE: &str =
    "cell_id,rsrp\n1001,-85\n1002,-110\n1003,-999\n1001,-95\n1002,-105\n";

fn analyze(payload: &str) -> Report {
    aggregate(parse(RawBatch { id: 17, payload: payload.to_owned() }))
}

fn main() {
    let report = analyze(EXAMPLE);
    println!("batch={}, rejected={}", report.id, report.rejected);
    for (cell, (count, sum)) in report.cells {
        println!("{cell}: n={count}, avg={:.1} dBm", sum as f64 / count as f64);
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn sample_and_batch_id() {
        let report = analyze(EXAMPLE);
        assert_eq!(report.id, 17);
        assert_eq!(report.cells.get(&1001), Some(&(2, -180)));
        assert_eq!(report.cells.get(&1002), Some(&(2, -215)));
        assert_eq!(report.rejected, 1);
    }

    #[test]
    fn empty_or_header_only() {
        for input in ["", "cell_id,rsrp\n"] {
            let report = analyze(input);
            assert!(report.cells.is_empty());
            assert_eq!(report.rejected, 0);
        }
    }

    #[test]
    fn rejects_wrong_column_count() {
        assert_eq!(analyze("cell_id,rsrp\n1\n1,-90,x\n").rejected, 2);
    }

    #[test]
    fn rejects_invalid_numbers() {
        assert_eq!(analyze("cell_id,rsrp\nx,-90\n1,NaN\n-1,-90\n").rejected, 3);
    }

    #[test]
    fn respects_inclusive_bounds() {
        let report = analyze("cell_id,rsrp\n1,-140\n1,-44\n1,-141\n1,-43\n");
        assert_eq!(report.cells.get(&1), Some(&(2, -184)));
        assert_eq!(report.rejected, 2);
    }

    #[test]
    fn reconciles_input_rows() {
        let report = analyze(EXAMPLE);
        let accepted: u64 = report.cells.values().map(|&(count, _)| count).sum();
        assert_eq!(accepted + report.rejected as u64, 5);
    }
}
```

```sh
cargo run
cargo test
```

```text
batch=17, rejected=1
1001: n=2, avg=-90.0 dBm
1002: n=2, avg=-107.5 dBm
```

`BTreeMap` 让输出顺序固定，便于对账和测试。如果只有聚合输出需要排序，可以比较 `HashMap` 聚合后再排序；先固定输入和验收结果，再测时间和分配次数。本期不把容器转移或原地过滤当作吞吐量结论。

参考：[Rust Book：所有权](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html) · [Rust Book：引用与借用](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)
