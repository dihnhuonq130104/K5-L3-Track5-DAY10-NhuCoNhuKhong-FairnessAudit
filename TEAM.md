# TEAM · Track 5 · Day 10

- **Tên nhóm** NhuCoNhuKhong
- **Lớp** E305
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | laminh-h | | | **Lab 10 Phần A bước 1–3:** huấn luyện v1, đo công bằng, dẫn thảo luận chọn chỉ số và ngưỡng, giảm thiểu (`ngay-10/dac-trung-v2.txt`, chạy v2 `--so-sanh v1`), `kiem-dinh.md` mục 1–3. **Phần B:** mục 2 Rashomon. |
| 2 | dihnhuonq130104 | | | **Checkpoint 2:** chép bản Ngày 9 (`so-dang-ky-ai.csv`, `chinh-sach-ai.md`, `danh-gia-tac-dong.md`, `charter-v0.md`), điền `capstone/checkpoint-2.md` (phiếu tự kiểm, soát chéo A10, điểm yếu nhất), mục Ngày 10 của Charter, chạy `python3 -m labkit --checkpoint-2`, push cuối. **Phần B:** mục 0 thẻ vai, mục 4 thiếu nhân khẩu học. |
| 3 | Thuydesign | | | **Lab 10 Phần A bước 4–5:** giải thích một hồ sơ v2 từ chối (`kiem-dinh.md` mục 4), `capstone/khung-ai/model-card.md` (đủ mười mục, có bản cho ứng viên), đề xuất cho Ủy ban (mục 5). **Phần B:** mục 3 khiếu nại, mục 5 fairness theatre. |
| 4 | nghongsan | | | **Lab 10 Phần A bước 6:** `ngay-10/lab-10.md` (ba câu có số từ `ket-qua/`), đối chiếu số bằng `kiem_kiem_dinh.py` và `python3 -m labkit`. **Phần B:** mục 1 giao thoa, mục 6 kiểm định LLM, gom `tra-loi.md` và commit `ket-qua/`. |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Biến đại diện | laminh-h | dihnhuonq130104, Thuydesign | nghongsan |
| Chu trình 2 · Đo công bằng | Thuydesign | laminh-h, nghongsan | dihnhuonq130104 |
| Chu trình 3 · Thư từ chối | dihnhuonq130104 | Thuydesign, nghongsan | laminh-h |
| Lab 10 | Thuydesign | dihnhuonq130104 | laminh-h, nghongsan |
| Checkpoint 2 · người trình bày nếu được gọi | Thuydesign | laminh-h, nghongsan | dihnhuonq130104 (trình bày) |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @laminh-h

- Việc đã làm: Huấn luyện v1, đọc báo cáo công bằng và chỉ ra khu vực là chênh lớn nhất (DI tỉnh lân cận 0.47); dẫn nhóm chốt DI ngưỡng 0.80 trước khi thử giảm thiểu; sửa dac-trung-v2.txt bỏ năm biến, chạy v2 so sánh v1 và điền kiem-dinh.md mục 1–3; chạy Rashomon (7 mô hình, 115 hồ sơ bị lật).
- Điều học được: Bỏ cột nhạy cảm không tự làm mô hình công bằng: phải đo trên kết quả từng nhóm, và sau giảm thiểu vẫn có chỉ số xấu đi (EO tuổi 0.03 lên 0.16, PP khu vực 0.01 lên 0.21) cần ghi ra chứ không giấu.

### @dihnhuonq130104

- Việc đã làm: Chép bản Ngày 9 (sổ đăng ký, chính sách AI, đánh giá tác động, Charter) sang fork này, cập nhật kiểm định gần nhất của A10, điền phiếu checkpoint-2.md và bảng soát chéo A10, viết mục Ngày 10 của Charter, chạy labkit --checkpoint-2; Phần B điền thẻ vai và mục thiếu nhân khẩu học (DI giới từ 0.82 đến 1.00).
- Điều học được: Mỗi bên liên quan muốn một thước đo khác nhau, nên phải chọn thước đo theo loại quyết định và ai chịu thiệt khi sai; và khi thiếu dữ liệu giới tính thì báo khoảng DI, không được đoán giới tính từ tên.

### @Thuydesign

- Việc đã làm: Viết thư từ chối cho H01232 và giải thích hồ sơ H00914 bị v2 từ chối bằng lời thường; viết model card đủ mười mục kèm bản cho ứng viên; viết đề xuất DUYET_CO_DIEU_KIEN cho Ủy ban; Phần B làm đường khiếu nại và bắt sáu đoạn lỗi trong báo cáo HireRank.
- Điều học được: Lý do thật không viết được vào thư (như nơi sống) là dấu hiệu đặc trưng đó không nên dùng; một báo cáo kiểm định “đẹp” có thể giấu lỗi bằng cách chọn thước đo sau khi xem số hay lược bỏ nhóm nhỏ.

### @nghongsan

- Việc đã làm: Viết ba câu trong lab-10.md có số từ ket-qua/, đối chiếu số bằng kiem_kiem_dinh.py và labkit; Phần B chạy giao thoa (ô Nữ × NOI_THANH impact ratio 0.72) và kiểm định LLM lọc CV (2/40 CV lật khi đổi danh tính, ngang gọi lại), gom tra-loi.md và các file ket-qua/.
- Điều học được: Từng chiều đều đạt bốn phần năm nhưng giao nhau vẫn có ô dưới 0.8, và nhóm nhỏ (40 người từ 50 tuổi, 55 nữ nội thành) có khoảng tin cậy quá rộng để kết luận; độ chính xác so với nhãn cũ không phải thước đo trung lập.
