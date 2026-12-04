---
languages:
  en: Partial evaluation
  zh: 部分求值
default: en
---

# Partial evaluation

**Partial evaluation** is the transformation of a program with its static inputs
fixed, producing a residual executable program.  Classical partial evaluation
fixes static inputs and returns a residual program; general partial evaluation
extends this, and its residual is a [[residual history]] rather than a bare
value.

Partial evaluation is distinct from a [[model implementation]], and its residual
is transported by the [[residual transport]].

# 部分求值

**部分求值**是固定程序静态输入、产生残差可执行程序的变换。经典部分求值固定静态输入并返回残差程序；
一般部分求值扩展之，其残差是残差历史而非裸值。

部分求值区别于模型实现，其残差由残差传输所传输。
