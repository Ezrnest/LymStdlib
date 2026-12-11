# 最大公因数

[English](README.en.md)

从 LymStdlib 仓库根目录执行。需要 `lymc`、`lym` 和已安装含数论包的 LymStdlib 0.1.0。

```sh
out=$(mktemp -d)
lymc check --project examples/programs/gcd
lymc euclid --project examples/programs/gcd --jar "$out/gcd.jar"
lym "$out/gcd.jar"
lymc euclid --project examples/programs/loop-gcd --jar "$out/loop-gcd.jar"
lym "$out/loop-gcd.jar"
```
