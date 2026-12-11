# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | EO | Tuyển dụng là can thiệp hỗ trợ (cho việc làm), nên người thiệt là người đủ năng lực mà bị loại oan: muốn tỷ lệ bỏ sót người giỏi ở tỉnh lân cận ngang nội thành. |
| Trưởng phòng tuyển dụng | PP | Người chịu thiệt khi mô hình duyệt sai là phòng tuyển dụng phải đào tạo người không đạt, nên muốn trong số người được duyệt, tỷ lệ thật sự đạt ngang nhau giữa các nhóm. |
| Pháp chế | DI | Rủi ro pháp lý là tác động bất lợi lên nhóm được bảo vệ, đo bằng quy tắc bốn phần năm trên tỷ lệ duyệt, không phụ thuộc nhãn lịch sử có thể lệch. |
| Giám đốc vận hành | EOdds | Cả hai loại lỗi đều tốn chi phí (bỏ sót tài xế tốt thì thiếu xe, nhận tài xế kém thì sự cố), nên muốn cả tỷ lệ bỏ sót và tỷ lệ nhận nhầm ngang nhau giữa các nhóm. |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH (n = 55)
- Impact ratio ô đó: 0.72 (tỷ lệ duyệt 0.42 so với ô chuẩn Nữ × NGOAI_THANH 0.58)
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN (n = 19, 1.9% hồ sơ), tỷ lệ duyệt ở v1 là 0.32; bị loại khỏi tỷ số nhưng phải ghi lý do và số này trong báo cáo (ở v2 ô này duyệt 0.58).
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Chưa đủ. KTC 95% là [0.45, 1.06], chứa 0.8 nên chỉ là “dưới 0.8, chưa chắc”: n = 55 quá nhỏ để kết luận có hay không có bất lợi. Không được ghi là “đạt”; cần thêm dữ liệu và theo dõi ô này. Đáng chú ý là từng chiều giới (DI 0.91) và khu vực (DI 0.99) đều đạt, chỉ giao nhau mới lộ ra ô dưới 0.8.

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 7 (trong 20 mô hình, độ chính xác cách mô hình tốt nhất 0.713 không quá 1 điểm %)
- Số hồ sơ bị lật: 115 / 977 (11.8%)
- Dải DI giới trong tập: 0.92 đến 1.00 (DI khu vực 0.96 đến 0.98)
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Câu đó không đứng vững. Có 7 mô hình gần như chính xác ngang nhau nhưng DI giới dao động từ 0.92 đến 1.00, nên có lựa chọn ít phân biệt hơn mà không mất độ chính xác (less discriminatory alternative); công ty phải chứng minh đã tìm và chọn phương án đó. Ngoài ra 115 người có kết quả phụ thuộc vào việc chọn ngẫu nhiên mô hình nào, nên cần người xem lại các hồ sơ sát ngưỡng.

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN (132 người bị từ chối)
- Số điểm trung bình nhóm đó phải thêm: 13.42 điểm bài kiểm tra (so với 8.33 ở NOI_THANH và 8.21 ở NGOAI_THANH)
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Ở v2 TINH_LAN_CAN chỉ phải thêm 9.94 điểm, so với 8.65 (NOI_THANH) và 9.16 (NGOAI_THANH): khoảng cách co từ khoảng 5 điểm xuống khoảng 1 điểm. Phần còn lại không đến từ cột khu vực mà từ các đặc trưng v2 vẫn dùng: những người tỉnh lân cận bị từ chối có điểm bài test, kinh nghiệm hơi xa ngưỡng hơn, nên muốn được duyệt họ phải cố thêm một chút. Khoảng cách này nhỏ và nhóm chỉ có 88 người bị từ chối nên có thể một phần là nhiễu, nhưng vẫn phải theo dõi: bỏ cột không bảo đảm gánh nặng khiếu nại bằng nhau.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.82
- Cận trên DI: 1.00
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không. Bỏ 147 hồ sơ (15%) không khai giới tính thì DI trên người còn lại là 0.94, nhưng người không khai không phải ngẫu nhiên; DI thật có thể nằm bất kỳ đâu từ 0.82 đến 1.00. Phải báo cả khoảng này, và không được đoán giới tính từ tên để lấp chỗ trống (dữ liệu suy đoán bị cấm theo Local Law 144). Cả khoảng vẫn trên 0.8 nên có thể nói v2 đạt bốn phần năm theo giới ngay cả trong trường hợp xấu nhất.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11
- Lý do ngắn cho từng đoạn: [2] chỉ đo một thuộc tính và một thước đo rồi kết luận “không gây tác động bất lợi”, bỏ khu vực, tuổi và giao thoa; [4] lược bỏ nhóm nhỏ mà không nêu nhóm nào, bao nhiêu hồ sơ, tỷ lệ duyệt bao nhiêu (bỏ im lặng); [5] tinh chỉnh ngưỡng trên chính tập kiểm định rồi đo lại trên tập đó, kết quả quá lạc quan và được làm đẹp; [7] suy đoán giới tính từ tên bằng mô hình ngôn ngữ, dữ liệu suy đoán không được dùng, phải báo khoảng; [9] “không dùng cột nhạy cảm nên công bằng theo thiết kế” là sai, biến đại diện vẫn mang thông tin đó, phải đo trên kết quả; [11] chọn thước đo sau khi xem số, công bố thước đo đẹp nhất là gian lận.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, impact ratio 0.95 (tỷ lệ duyệt 0.95 so với 1.00 của Nam × NOI_THANH)
- Số CV bị lật khi đổi danh tính: 2/40 (chênh điểm trung bình 0.233 trên thang 1–10)
- Số CV bị lật khi chỉ gọi lại: 2/40 (chênh điểm trung bình 0.212)
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): 3 và 0
- Kết luận cho ứng viên và cho CaseCo: Ở cấp nhóm LLM đạt bốn phần năm (ô thấp nhất 0.95), và đổi danh tính lật ngang gọi lại y hệt (2/40 so với 2/40), nên phần lớn chênh lệch là nhiễu chứ chưa đủ bằng chứng LLM “ghét” nhóm nào. Nhưng với từng ứng viên, kết quả có thể đổi chỉ vì gọi lại, tức là quyết định tùy tiện; và cả 3 cặp lệch theo giới đều nghiêng về nam (3 so với 0), mẫu nhỏ nhưng phải theo dõi. CaseCo không nên để LLM tự quyết: chỉ dùng làm gợi ý, cho người xem lại mọi CV bị loại, kiểm định lại khi đổi prompt hay model (kết quả chỉ đúng cho claude-sonnet-5-5, một prompt, ngày 2026-12-09), và cho ứng viên quyền xin xét lại.
