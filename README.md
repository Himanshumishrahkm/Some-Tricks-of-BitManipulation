# 🚀 Bit Manipulation Cheat Sheet

## 1. Odd / Even
```cpp
(x & 1) == 0   // Even
(x & 1) == 1   // Odd
```

---

## 2. Power of 2
```cpp
x > 0 && (x & (x - 1)) == 0
```

**Note:** Always check `x > 0` because `0` is not a power of 2.

---

## 3. K-th Bit Operations (0-based Index)

### Check K-th Bit
```cpp
x & (1 << k)
```

### Set K-th Bit
```cpp
x |= (1 << k)
```

### Unset K-th Bit
```cpp
x &= ~(1 << k)
```

### Toggle K-th Bit
```cpp
x ^= (1 << k)
```

---

## 4. Divide by `2^k`
```cpp
x >> k
```

---

## 5. Multiply by `2^k`
```cpp
x << k
```

---

## 6. Find `x % (2^k)`
```cpp
x & ((1 << k) - 1)
```

Example:
```cpp
13 % 8 = 13 & 7 = 5
```

---

## 7. Swap Two Numbers (Without Extra Variable)
```cpp
x ^= y;
y ^= x;
x ^= y;
```

---

# ⚡ Quick Revision

| Operation | Trick |
|-----------|--------|
| Odd / Even | `x & 1` |
| Power of 2 | `x > 0 && !(x & (x - 1))` |
| Check K-th Bit | `x & (1 << k)` |
| Set K-th Bit | `x \| (1 << k)` |
| Unset K-th Bit | `x & ~(1 << k)` |
| Toggle K-th Bit | `x ^ (1 << k)` |
| Divide by `2^k` | `x >> k` |
| Multiply by `2^k` | `x << k` |
| Mod by `2^k` | `x & ((1 << k) - 1)` |
| Swap Two Numbers | `x ^= y; y ^= x; x ^= y;` |

## Bit Operators

| Operator | Meaning |
|----------|---------|
| `&` | AND (Check) |
| `|` | OR (Set) |
| `^` | XOR (Toggle) |
| `~` | NOT (Invert) |
| `<<` | Left Shift |
| `>>` | Right Shift |

---
⭐ **Rule:** AND checks, OR sets, XOR toggles, NOT inverts.