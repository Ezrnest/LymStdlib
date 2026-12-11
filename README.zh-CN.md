# LymStdlib

[English](README.md)

LymStdlib 是 [Lym](https://github.com/Ezrnest/Lym) 的可选源码库，在编译器随附的 Prelude 上提供集合、数论、文本处理和经过证明的算法。项目显式选择库版本，通过普通的 Lym 导入语句使用所需的包。

## 计算自然数幂

使用 Lym 0.43 的编译器和运行器，运行时选择 JDK 28。若需从 Lym 源码本地安装，准备 JDK 25 和 JDK 28，在 Lym 仓库运行 `./gradlew :toolchain:installJvmDist :runtime-jvm:installDist`，再将该仓库中的 `src/toolchain/build/install/lymc/bin` 和 `src/runtime-jvm/build/install/lym/bin` 加入 `PATH`。

在 LymStdlib 仓库根目录，把[幂运算提供方](stdlib/lym/math/nat/power/Basic.lymx)和[示例客户](examples/programs/separate-power/app/Main.lym)复制到不同的临时目录。发布命令检查提供方，在同一目录写入 `.lymlib` 逻辑接口、JVM 库和 `lym-stdlib-release.properties` 版本描述符。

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

发布成功后，删除临时目录中的提供方源码副本，使用已发布的扩展检查、编译并运行客户。客户从公开接口取得 `natPow` 的零次幂和后继幂方程，运行入口计算 `2⁵`。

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

预期输出如下。

```text
result: 32
```

Lym 0.43 的[安装版验收](https://github.com/Ezrnest/Lym/blob/main/tools/check_installed_toolchain.py)使用固定的 LymStdlib 0.42.0 源码。已有记录覆盖幂与数论提供方，以及分别通过已发布的逻辑接口和 JVM 库编译运行的两个独立客户。两个客户分别返回 `32` 和 `[21, 21, 21, 0, 1]`，信任报告均为空公理。本例发布的范围为幂运算包。

## 库内容

- [集合](stdlib/lym/collections)提供向量、有序映射、集合、查找及带规格的排序。
- [自然数运算](stdlib/lym/math/nat)提供幂、整除、商余和最大公因数。[整数运算](stdlib/lym/math/int)还包括有符号字运算及范围规格。
- [文本处理](stdlib/lym/text)提供增量解码和结构化解析。[文本聚合示例](examples/programs/text-aggregate/aggregate/Main.lym)组合分块输入和结构化错误报告。
- [整数下标示例](examples/programs/checked-integer-index.lym)用 `@indexBounds()` 和 `@indexBoundsWithin(span)` 证明下标和切片边界。

使用经典逻辑、选择或外延性的库包依赖 Lym 工具链中相应的显式选择公理。检查器在信任报告中记录这些公理的使用。

## 许可证

LymStdlib 的源码、证明、文档和示例采用 [Apache License 2.0](LICENSE)。第三方材料沿用各自的许可证。
