# LymStdlib

[English](README.md)

LymStdlib 是 [Lym](https://github.com/Ezrnest/Lym) 的可选源码库，在编译器随附的 Prelude 上提供集合、数论、文本处理和经过证明的算法。

## 在项目中使用

使用 Lym 0.1.0 JVM 工具链和 Valhalla JDK 28。按 [Lym 安装指南](https://github.com/Ezrnest/Lym/blob/main/README.zh-CN.md#从源码安装)设置并保留 `JAVA_HOME` 与 `LYM_TOOLCHAIN`。选用标准库的项目使用 `LYM_TOOLCHAIN` 下的 JVM 编译器核验和构建。

将配套的逻辑接口、JVM 库和 `lym-stdlib-release.properties` 一同安装到 `$LYM_TOOLCHAIN/extensions/LymStdlib/0.1.0/`。如果手头只有本仓源码，以下命令将自然数幂包安装到一个新的版本目录。该安装只包含此次发布的包。 从 LymStdlib 仓库根目录执行。

```sh
release="$LYM_TOOLCHAIN/extensions/LymStdlib/0.1.0"
mkdir -p "$release"
"$LYM_TOOLCHAIN/bin/lymc" publish-jvm --stdlib-source . \
  --main lym.math.nat.power.natPow \
  --interface "$release/LymStdlib.lymlib" --jar "$release/LymStdlib.jar" \
  stdlib/lym/math/nat/power/Basic.lymx
```

在自己的项目中，将以下一行加入 `lym.project`。通过 `import lym.math.nat.power.natPow` 可使用幂运算。

```text
dependency stdlib LymStdlib "0.1.0"
```

```sh
"$LYM_TOOLCHAIN/bin/lymc" check --project .
```

## 库内容

- [集合](stdlib/lym/collections)提供向量、有序映射、集合、查找及带规格的排序。
- [自然数运算](stdlib/lym/math/nat)提供幂、整除、商余和最大公因数。[整数运算](stdlib/lym/math/int)还包括有符号字运算及范围规格。
- [文本处理](stdlib/lym/text)提供增量解码和结构化解析。
- [整数下标策略](stdlib/lym/proof/plan/intindex)用于证明下标和切片边界。

使用经典逻辑、选择或外延性的库包依赖 Lym 工具链提供的相应显式导入公理。检查器在信任报告中记录这些公理的使用。

## 许可证

LymStdlib 的源码、证明和文档采用 [Apache License 2.0](LICENSE)。第三方材料沿用各自的许可证。
