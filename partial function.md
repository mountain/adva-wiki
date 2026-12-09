---
languages:
  en: Partial function
  zh: 部分函数
default: en
---

# Partial function

A **partial function** is a function undefined on part of its domain.  In AEG
evaluation is a partial function $\nu:\mathbb E[\mathbb Q]\to\mathbb Q$,
undefined exactly when a division by zero occurs during the recursive
evaluation, and given inductively on the expression tree.

The partial function is the source of the [[evaluation order]] and the
[[evaluation history]]; it is distinct from [[partial evaluation]], which is a
program transformation.

# 部分函数

**部分函数**是在其定义域一部分上未定义的函数。在 AEG 中求值是部分函数
$\nu:\mathbb E[\mathbb Q]\to\mathbb Q$，恰在递归求值中出现除零时未定义，且在表达式树上归纳给出。

部分函数是求值序与求值历史的来源；它区别于作为程序变换的部分求值。
