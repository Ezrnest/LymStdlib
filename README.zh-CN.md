# LymStdlib

[English](README.md)

LymStdlib 是 [Lym](https://github.com/Ezrnest/Lym) 的可选源码库，在编译器随附的 Prelude 上提供集合、数论、文本处理和经过证明的算法。

## 在项目中使用

使用 Lym 0.1.0 工具链和 JDK 28。安装已发布的 LymStdlib 0.1.0 接口与 JVM 库后，在 `lym.project` 中选择该版本，再用普通的 Lym 导入语句使用所需的包。

```text
dependency stdlib LymStdlib "0.1.0"
```

## 库内容

- [集合](stdlib/lym/collections)提供向量、有序映射、集合、查找及带规格的排序。
- [自然数运算](stdlib/lym/math/nat)提供幂、整除、商余和最大公因数。[整数运算](stdlib/lym/math/int)还包括有符号字运算及范围规格。
- [文本处理](stdlib/lym/text)提供增量解码和结构化解析。
- [整数下标策略](stdlib/lym/proof/plan/intindex)用于证明下标和切片边界。

使用经典逻辑、选择或外延性的库包依赖 Lym 工具链提供的相应显式导入公理。检查器在信任报告中记录这些公理的使用。

## 许可证

LymStdlib 的源码、证明和文档采用 [Apache License 2.0](LICENSE)。第三方材料沿用各自的许可证。
