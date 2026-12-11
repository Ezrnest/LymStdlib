# Greatest common divisor

[简体中文](README.md)

Run from the LymStdlib repository root with `lymc`, `lym`, and LymStdlib 0.1.0 with its number-theory packages installed.

```sh
out=$(mktemp -d)
lymc check --project examples/programs/gcd
lymc euclid --project examples/programs/gcd --jar "$out/gcd.jar"
lym "$out/gcd.jar"
lymc euclid --project examples/programs/loop-gcd --jar "$out/loop-gcd.jar"
lym "$out/loop-gcd.jar"
```
