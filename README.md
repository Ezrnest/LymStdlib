# LymStdlib

[简体中文](README.zh-CN.md)

LymStdlib is an optional source library for [Lym](https://github.com/Ezrnest/Lym). It adds collections, number theory, text processing, and proved algorithms to the Prelude bundled with the compiler. Projects select an exact library version and import its packages as ordinary Lym modules.

## Compute a natural-number power

Use the Lym 0.43 compiler and launcher with JDK 28. To install them locally from the Lym source repository, make JDK 25 and JDK 28 available and run `./gradlew :toolchain:installJvmDist :runtime-jvm:installDist` there. Add `src/toolchain/build/install/lymc/bin` and `src/runtime-jvm/build/install/lym/bin` from that repository to your `PATH`.

From the LymStdlib repository root, copy the [power provider](stdlib/lym/math/nat/power/Basic.lymx) and [example client](examples/programs/separate-power/app/Main.lym) to separate temporary directories. The publication command checks the provider and writes its `.lymlib` logical interface, JVM library, and `lym-stdlib-release.properties` descriptor to the same directory.

```sh
work=$(mktemp -d)
provider="$work/provider"
client="$work/client"
toolchain_home="$work/toolchain"
release="$toolchain_home/extensions/LymStdlib/0.42.0"
power=stdlib/lym/math/nat/power/Basic.lymx

mkdir -p "$provider/$(dirname "$power")" "$client/src/app" "$release"
cp lym-stdlib.properties "$provider/"
cp "$power" "$provider/$power"
cp examples/programs/separate-power/app/Main.lym "$client/src/app/Main.lym"

lymc publish-jvm --stdlib-source "$provider" --main lym.math.nat.power.natPow \
  --interface "$release/LymStdlib.lymlib" --jar "$release/LymStdlib.jar" \
  "$provider/$power"
```

After publication succeeds, remove the temporary copy of the provider source. Check and compile the client using the published extension. Its proofs use the public zero and successor equations for `natPow`, and its runtime entry computes `2⁵`.

```sh
rm "$provider/$power"
cat > "$client/lym.project" <<'EOF'
source "src"
dependency stdlib LymStdlib "0.42.0"
run main "src/app/Main.lym" main
EOF

(
  export LYMC_OPTS="${LYMC_OPTS:+$LYMC_OPTS }\"-Dlymc.home=$toolchain_home\""
  lymc check --project "$client"
  lymc main --project "$client" --jar "$client/main.jar"
  lym "$client/main.jar"
)
```

Expected output

```text
result: 32
```

Lym 0.43's [installed-toolchain check](https://github.com/Ezrnest/Lym/blob/main/tools/check_installed_toolchain.py) uses pinned LymStdlib 0.42.0 sources. Its recorded scope is the power and number-theory providers, with two independent clients that use the published interface and JVM library. The clients return `32` and `[21, 21, 21, 0, 1]`, respectively, and their trust reports contain no axioms. The example above publishes just the power package.

## Library contents

- [Collections](stdlib/lym/collections) include vectors, ordered maps, sets, searches, and sorting with specifications.
- [Natural-number arithmetic](stdlib/lym/math/nat) includes powers, divisibility, quotient and remainder, and greatest common divisors. [Integer arithmetic](stdlib/lym/math/int) includes signed-word operations and their range specifications.
- [Text processing](stdlib/lym/text) includes incremental decoding and structured parsing. The [text aggregation example](examples/programs/text-aggregate/aggregate/Main.lym) combines chunked input with structured error reports.
- The [integer indexing example](examples/programs/checked-integer-index.lym) uses `@indexBounds()` and `@indexBoundsWithin(span)` to prove index and slice bounds.

Packages that use classical logic, choice, or extensionality depend on the corresponding opt-in axioms supplied by the Lym toolchain. Their use is recorded in the checker's trust report.

## License

LymStdlib's source, proofs, documentation, and examples are licensed under the [Apache License 2.0](LICENSE). Third-party materials retain their own licenses.
