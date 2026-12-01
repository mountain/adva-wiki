---
languages:
  en: Copy history
  zh: 复制历史
default: en
---

# Copy history

The **copy history** is the record of copy operations — the copy parent/child
history, distinct from the operation history.  For a copy, spatial multiplicity
increases and temporal history grows, while a swap does not create a copy
history; a copy slice retains both copy and operation history.

The copy history is part of the [[occurrence history]], finer than the
[[source history]], and it must be retained: promotion must not erase the copy,
schedule, or trial history of the [[process history]].

# 复制历史

**复制历史**是复制运算的记录——复制父子历史，区别于运算历史。复制使空间重数增加、时间历史增长，
而交换不创建复制历史；复制切片保留复制与运算历史两者。

复制历史是出现历史的一部分，比源历史更细，且必须被保留：晋升不得抹除过程历史的复制、调度或
试验历史。
