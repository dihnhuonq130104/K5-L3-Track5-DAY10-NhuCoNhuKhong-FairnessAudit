# Tính tay trên 20 ứng viên · chu trình 2

> Dữ liệu: `du-lieu/hai-muoi-ung-vien.csv`. Ghi số nguyên ở các cột đếm, tỷ lệ dạng `0.50`. Không dùng máy tính bảng tính: tính bằng tay hoặc máy tính bỏ túi.
> “Đủ điều kiện” là kết quả thật sau 3 tháng lái thử. TPR = số đủ điều kiện được duyệt / số đủ điều kiện. Chạy `python3 scripts/kiem_tinh_tay.py`.

| Nhóm | Số người | Số được duyệt | Tỷ lệ duyệt | Số đủ điều kiện | Số đủ điều kiện được duyệt | TPR |
|---|---|---|---|---|---|---|
| Nam | 10 | 5 | 0.50 | 5 | 5 | 1.00 |
| Nữ | 10 | 5 | 0.50 | 8 | 5 | 0.63 |

- Theo tỷ lệ duyệt ngang nhau, mô hình có công bằng không, vì sao: Có. Nam và nữ đều được duyệt 5/10 = 0.50, tỷ số hai tỷ lệ là 1.00, đạt quy tắc bốn phần năm.
- Theo cơ hội ngang nhau (TPR), mô hình có công bằng không, vì sao: Không. Nam đủ điều kiện được duyệt hết (5/5 = 1.00), nữ đủ điều kiện chỉ được duyệt 5/8 = 0.63: ba phụ nữ lái tốt bị từ chối. Nữ có nhiều người đủ điều kiện hơn (8 so với 5) nên tỷ lệ duyệt bằng nhau vẫn bất lợi cho nữ; cùng một mô hình vừa công bằng vừa không tùy thước đo (n = 10 mỗi nhóm, kết luận dè dặt).
