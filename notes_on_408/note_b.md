---
title: 笔记B - 链表与树
date: 2026-06-26
tags:
  - 408
  - 链表
  - 树
---

# 笔记B：链表与树

## 链表 ^link-section

链表是线性表的链式存储实现，回顾 [[note_a#时间复杂度|时间复杂度分析]]。

### 单链表

```c
typedef struct LNode {
    int data;
    struct LNode *next;
} LNode, *LinkList;
```

### 双链表

相比 [[note_a|笔记A]] 中提到的内容，这里补充代码实现。

## 二叉树

树的存储也涉及类似链表的指针思想，参考 [[note_a]] 中的基础概念。

## 相关笔记

- [[note_a]]
