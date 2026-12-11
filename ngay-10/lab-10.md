# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: Độ chính xác giảm từ 0.708 (v1) xuống 0.692 (v2). Độ chính xác đo mức mô hình giống quyết định cũ của nhân viên, mà quyết định cũ chỉ duyệt 0.38 người ở tỉnh lân cận so với 0.57 ở nội thành. Vì vậy v1 chính xác hơn một phần vì lặp lại thiên lệch đó tốt hơn; mất 0.016 điểm là giá của việc thôi loại người theo nơi sống (DI khu vực 0.47 → 0.99).
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: EO giới tính vẫn 0.12 (TPR nam 0.74, nữ 0.62, n nữ = 122), EO nhóm tuổi tăng lên 0.16 và PP khu vực tăng lên 0.21. Nhóm đề nghị buộc khai và xác minh năm kinh nghiệm thay vì để trống, thu nhãn mới từ kết quả lái thử thật thay cho quyết định cũ, và cho nhân viên xem lại hồ sơ sát ngưỡng.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: Với n = 40, nhóm thấy v1 duyệt nhóm này ít hơn (0.42 so với 0.54, DI 0.78) và v2 đưa DI lên 0.95. Nhưng chỉ cần vài người đổi kết quả là tỷ lệ đổi vài điểm, nên không kết luận chắc là v1 phân biệt tuổi hay v2 đã công bằng; EO 0.16 ở v2 cũng có thể là nhiễu. Cần thêm dữ liệu và kiểm định lại trước khi khẳng định.

## Nguồn đã kiểm lại

- Số liệu v1, v2: ket-qua/v1-cong-bang.md, ket-qua/v2-cong-bang.md, ket-qua/v1-mo-hinh.json, ket-qua/v2-mo-hinh.json (script ghi ra, chép không làm tròn lại).
- Quy tắc bốn phần năm, các thước đo DP, DI, EO, EOdds, PP và căn cứ cấm phân biệt theo tuổi, hôn nhân trong Bộ luật Lao động 2019: kiểm lại với du-lieu/tom-tat-cong-bang-giai-thich.md (bản diễn giải dạy học, không phải văn bản pháp luật). Không dùng số điều, mức phạt hay ngày nào chưa kiểm lại được với nguồn.
- Giải thích H00914: đầu ra python3 scripts/giai_thich.py --ten v2 --ho-so H00914.

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
