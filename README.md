# LymStdlib

[简体中文](README.zh-CN.md)

LymStdlib is an optional source library for [Lym](https://github.com/Ezrnest/Lym). It adds collections, number theory, text processing, and proved algorithms to the Prelude bundled with the compiler.

## Use in a project

Use the Lym 0.1.0 JVM toolchain with Valhalla JDK 28. Follow the [Lym installation guide](https://github.com/Ezrnest/Lym#build-and-install-from-source) and keep `JAVA_HOME` and `LYM_TOOLCHAIN` set. Use the JVM compiler from `LYM_TOOLCHAIN` to check and build projects that select the library.

Install the matching logical interface, JVM library, and `lym-stdlib-release.properties` together under `$LYM_TOOLCHAIN/extensions/LymStdlib/0.1.0/`. If you only have this source checkout, the commands below install the natural-number power package into a new release directory. That installation contains only the packages published by the command. Run from the LymStdlib repository root.

```sh
release="$LYM_TOOLCHAIN/extensions/LymStdlib/0.1.0"
mkdir -p "$release"
"$LYM_TOOLCHAIN/bin/lymc" publish-jvm --stdlib-source . \
  --main lym.math.nat.power.natPow \
  --interface "$release/LymStdlib.lymlib" --jar "$release/LymStdlib.jar" \
  stdlib/lym/math/nat/power/Basic.lymx
```

From the root of your own project, add this line to `lym.project`. The power package is available as `import lym.math.nat.power.natPow`.

```text
dependency stdlib LymStdlib "0.1.0"
```

```sh
"$LYM_TOOLCHAIN/bin/lymc" check --project .
```

## Library contents

- [Collections](stdlib/lym/collections) include vectors, ordered maps, sets, searches, and sorting with specifications.
- [Natural-number arithmetic](stdlib/lym/math/nat) includes powers, divisibility, quotient and remainder, and greatest common divisors. [Integer arithmetic](stdlib/lym/math/int) includes signed-word operations and their range specifications.
- [Text processing](stdlib/lym/text) includes incremental decoding and structured parsing.
- [Integer indexing tactics](stdlib/lym/proof/plan/intindex) prove index and slice bounds.

Packages that use classical logic, choice, or extensionality depend on the corresponding opt-in axioms supplied by the Lym toolchain. The checker's trust report records each use.

## License

LymStdlib's source, proofs, and documentation are licensed under the [Apache License 2.0](LICENSE). Third-party materials retain their own licenses.
