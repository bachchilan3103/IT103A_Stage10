# KẾT QUẢ BÀI TẬP N4
**Họ tên:** Bạch Chí Lân  

## 1. Kết quả đo ở màn hình 390 px

| Thẻ | Bề rộng | Chiều cao |
|---|---:|---:|
| Thẻ 1 | 171 px | 109.2 px |
| Thẻ 2 | 171 px | 109.2 px |
| Thẻ 3 | 358 px | 86.8 px |

Hai thẻ đầu nằm cùng một hàng, thẻ thứ ba tự xuống hàng.

## 2. Kết quả đo ở màn hình 1280 px

| Thẻ | Bề rộng | Chiều cao |
|---|---:|---:|
| Thẻ 1 | 405.3 px | 86.8 px |
| Thẻ 2 | 405.3 px | 86.8 px |
| Thẻ 3 | 405.3 px | 86.8 px |

Cả ba thẻ nằm trên cùng một hàng và có kích thước bằng nhau.

## 3. Giải thích

Các thẻ cùng hàng có chiều cao bằng nhau mà không cần đặt `height` vì Flexbox mặc định sử dụng `align-items: stretch`. Thuộc tính này tự kéo giãn các thẻ theo chiều cao của thẻ cao nhất trong cùng một hàng.

Khi màn hình rộng 390 px, hai thẻ đầu nằm cùng hàng, thẻ thứ ba tự xuống hàng nhờ `flex-wrap: wrap`.