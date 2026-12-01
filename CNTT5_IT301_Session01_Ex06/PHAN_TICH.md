# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên

**Phép `batch / 2`** trong Python 3 trả về kiểu **`float`** (số thực), ví dụ `625 / 2 = 312.5`. Điều này gây ra kết quả lô là số thực (312.5, 488.28125) thay vì số nguyên.

**Biểu thức chia đôi làm tròn lên (ceiling division) chỉ dùng số nguyên:**
```python
(batch + 1) // 2
```

**Kiểm tra với 625 đơn:**
- `(625 + 1) // 2 = 626 // 2 = 313` (nửa lớn hơn nhận thêm 1)
- Nửa nhỏ hơn: `625 // 2 = 312`
- Tổng: `313 + 312 = 625` ✓ không mất đơn

## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | batch trước | Điều kiện `batch >= capacity` | batch sau (`/ 2`) |
|---|---|---|---|
| 1 | 1000 | `1000 >= 500` → **True** | 500.0 |
| 2 | 500.0 | `500.0 >= 500` → **True** | 250.0 |
| 3 | 250.0 | `250.0 >= 500` → **False** | (dừng) |

**Vì sao bị chia thêm một lần:** Khi `batch == capacity` (500), điều kiện `>=` vẫn **True**, nên chia tiếp thành 250. Nhưng quy tắc: "Lô có đúng `capacity` đơn là đã đạt, **không chia nữa**."

**Cách sửa điều kiện:** Đổi `>=` thành `>`:
```python
while batch > capacity:
```

Chạy lại với điều kiện `>`:
| Lượt | batch trước | Điều kiện `batch > capacity` | batch sau |
|---|---|---|---|
| 1 | 1000 | `1000 > 500` → **True** | 500 |
| 2 | 500 | `500 > 500` → **False** | (dừng, trả về 500) ✓ |

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

| Lượt | batch (với `/ 2`) | batch (với `// 2`) |
|---|---|---|
| 1 | 100.0 | 100 |
| 2 | 50.0 | 50 |
| 3 | 25.0 | 25 |
| ... | ... | ... |
| ∞ | tiến dần về 0 nhưng **không bao giờ ≤ 0** | tiến dần về 0 nhưng **không bao giờ ≤ 0** |

**Vì sao không dừng:** Với `capacity = 0`, điều kiện `batch >= 0` hoặc `batch > 0` **luôn True** vì `batch` luôn dương (chia đôi số dương mãi không bao giờ thành ≤ 0). Dù dùng `/` hay `//`, vòng lặp đều lặp vô hạn.

**Kiểm tra cần thêm trước vòng lặp:**
```python
if capacity <= 0:
    return None
```

## 4. Số lần chia đôi theo n (capacity = 500)

| n | Số lần chia (tính toán) |
|---|---|
| 1.000 | 1 (1000 → 500) |
| 10.000 | 5 (10000 → 5000 → 2500 → 1250 → 625 → 313) |
| 100.000 | 8 (100000 → 50000 → 25000 → 12500 → 6250 → 3125 → 1563 → 782 → 391) |
| 1.000.000 | 11 (1000000 → 500000 → 250000 → 125000 → 62500 → 31250 → 15625 → 7813 → 3907 → 1954 → 977 → 489) |

**Khi n tăng 10 lần, số lần chia tăng thêm bao nhiêu?**
- 1.000 → 10.000: +4 lần
- 10.000 → 100.000: +3 lần
- 100.000 → 1.000.000: +3 lần

→ Trung bình **tăng ~3.3 lần** (≈ log₂(10) ≈ 3.32), không tăng 10 lần.

## 5. Vì sao là O(log n)

- Mỗi lần chia đôi, số đơn của lô lớn nhất giảm **xấp xỉ một nửa**.
- Số lần chia = số lần chia 2 liên tiếp cho n đến khi ≤ capacity ≈ **log₂(n / capacity)**.
- Khi n tăng 1000 lần (1.000 → 1.000.000), số lần chia chỉ tăng thêm ~10 (1 → 11).
- Đây là đặc trưng của **logarithm**: tăng chậm, không phụ thuộc tuyến tính vào n.

**Tài liệu không cần ghi cơ số của log** vì: `log₂(n) = log₁₀(n) / log₁₀(2)` — chỉ khác một hằng số. Big-O bỏ hằng số, nên `O(log₂ n) = O(log₁₀ n) = O(ln n) = O(log n)`.

## 6. Ước lượng với 8.000.000 đơn

- `log₂(8.000.000 / 500) = log₂(16.000) = log₂(16 × 1000) = 4 + log₂(1000) ≈ 4 + 9.97 ≈ 14`
- Ước lượng: **14 lần chia**

**Kiểm chứng chạy chương trình:** `(14, 489)` — khớp chính xác ước lượng 14 lần.
