# Syntax Guide

This page covers the foundational syntax of LyncLang.

## Variables and Mutability

LyncLang enforces strict mutability rules to prevent accidental state changes.

| Keyword | Type | Description |
| :--- | :--- | :--- |
| **let** | Immutable | Use for constants or values that should not change. |
| **mut** | Mutable | Use for variables that require reassignment. |

### Examples

```lynclang
let version = 1.0
mut status = "initializing"

status = "running" // Valid
// version = 1.1   // This would throw a compiler error