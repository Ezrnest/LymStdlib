# LymStdlib

[简体中文](README.zh-CN.md)

LymStdlib is an optional source library for [Lym](https://github.com/Ezrnest/Lym). It adds collections, number theory, text processing, and proved algorithms to the Prelude bundled with the compiler.

## Use in a project

Use the Lym 0.1.0 toolchain with JDK 28. After installing the published LymStdlib 0.1.0 interface and JVM library, select that release in `lym.project` and import the packages as ordinary Lym modules.

```text
dependency stdlib LymStdlib "0.1.0"
```

## Library contents

- [Collections](stdlib/lym/collections) include vectors, ordered maps, sets, searches, and sorting with specifications.
- [Natural-number arithmetic](stdlib/lym/math/nat) includes powers, divisibility, quotient and remainder, and greatest common divisors. [Integer arithmetic](stdlib/lym/math/int) includes signed-word operations and their range specifications.
- [Text processing](stdlib/lym/text) includes incremental decoding and structured parsing.
- [Integer indexing tactics](stdlib/lym/proof/plan/intindex) prove index and slice bounds.

Packages that use classical logic, choice, or extensionality depend on the corresponding opt-in axioms supplied by the Lym toolchain. The checker's trust report records each use.

## License

LymStdlib's source, proofs, and documentation are licensed under the [Apache License 2.0](LICENSE). Third-party materials retain their own licenses.
