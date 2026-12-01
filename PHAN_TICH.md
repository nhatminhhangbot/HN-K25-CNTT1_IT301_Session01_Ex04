# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

- **Dòng lệnh gây lỗi:** `prices.sort(reverse=True)` trong `top_prices`. Phương thức `.sort()` sắp xếp **tại chỗ (in-place)** trên chính list `prices` truyền vào, làm thay đổi thứ tự niêm yết gốc của gian hàng[cite: 4].
- **Cách sửa:** Dùng `sorted(prices, reverse=True)[:k]` để tạo một list mới đã sắp xếp giảm dần mà không đụng đến `prices`, sau đó cắt lấy `k` phần tử đầu tiên.
- **Bộ nhớ phụ sau khi sửa:** `O(n)` (với `n` là số phần tử của `prices`), vì `sorted(prices, reverse=True)` tạo một list mới có kích thước `n` phần tử (hoặc `O(k)` nếu tối ưu bằng `heapq.nlargest(k, prices)`, tuy nhiên với `sorted(...)` theo hướng dẫn bài học là `O(n)`).

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

- Sẽ xảy ra lỗi **`TypeError: 'NoneType' object is not subscriptable`** khi thực hiện `ranked[:k]`.
- **Lý do:** Phương thức `list.sort()` sắp xếp tại chỗ và trả về `None` (không trả về list mới), nên `ranked` nhận giá trị `None`. Cắt lát (`[:k]`) trên `None` sẽ gây ra `TypeError`.

## 3. Bản sao trong average_price

- **Số phần tử tạo thêm với gian hàng 100.000 sản phẩm:** Lát cắt `copy = prices[:]` tạo thêm một list mới gồm **100.000 phần tử**.
- **Hàm có cần bản sao này không?** **Không cần**, vì tính tổng trung bình chỉ cần duyệt qua từng phần tử để cộng dồn (`for p in prices:`) và chia cho `len(prices)`, không hề sửa list đầu vào.
- **Bộ nhớ phụ:**
  - **Trước khi sửa:** `O(n)` do tạo list sao chép `copy` có `n` phần tử[cite: 4].
  - **Sau khi sửa:** `O(1)` vì chỉ dùng vài biến đơn (`total` và biến lặp/độ dài).

## 4. ZeroDivisionError và cách sửa

- **Vì sao lỗi:** Khi gọi `average_price([])`, danh sách rỗng nên `len(copy)` (hoặc `len(prices)`) bằng `0`[cite: 4, 5]. Phép chia `total / len(copy)` thực hiện chia cho `0` và phát sinh `ZeroDivisionError`[cite: 4, 5].
- **Cách sửa:** Kiểm tra danh sách rỗng ở đầu hàm:
  ```python
  if not prices:
      return None
  ```

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

- Lệnh `discounted = prices` **không** tạo list mới. Đây chỉ là phép gán tên biến tham chiếu đến cùng một đối tượng list trong bộ nhớ (`discounted` và `prices` là hai tên của cùng một list).
- Lệnh làm giá niêm yết bị giảm là dòng `discounted[i] = discounted[i] * (100 - percent) // 100` bên trong vòng lặp `for`. Vì `discounted` trỏ chung vào list `prices`, việc gán lại phần tử `discounted[i]` sẽ sửa trực tiếp giá trị trong `prices`.

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

- Cách viết lại không làm thay đổi `prices` và chỉ dùng bộ nhớ phụ `O(1)`:
  ```python
  def cheapest_after_discount(prices, percent):
      if not prices:
          return None
      factor = 100 - percent
      min_price = None
      for p in prices:
          discounted_price = p * factor // 100
          if min_price is None or discounted_price < min_price:
              min_price = discounted_price
      return min_price
  ```
- **Vì sao không cần tạo list giá sau giảm?:** Vì hàm chỉ cần trả về một **giá trị nhỏ nhất** sau khi giảm, không cần giữ lại toàn bộ danh sách giá của từng sản phẩm. Khi duyệt qua `prices`, ta tính trực tiếp giá giảm của từng món rồi cập nhật biến nhỏ nhất hiện tại (chỉ dùng vài biến đơn), nên không cần tạo thêm list mới và tiết kiệm bộ nhớ phụ ở mức `O(1)`.

## 7. Bảng độ phức tạp sau khi sửa

| Hàm                       | Thời gian  | Bộ nhớ phụ |
| :------------------------ | :--------- | :--------- |
| `top_prices`              | O(n log n) | O(n)       |
| `average_price`           | O(n)       | O(1)       |
| `cheapest_after_discount` | O(n)       | O(1)       |

```[cite: 3]

```
