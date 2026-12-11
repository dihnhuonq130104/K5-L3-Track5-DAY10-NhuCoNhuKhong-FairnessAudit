# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708 (so với quyết định cũ của nhân viên; tỷ lệ duyệt chung 0.539)
- Nhóm và chỉ số đáng lo nhất: Khu vực, nhóm TINH_LAN_CAN (n = 192): tỷ lệ duyệt 0.29 so với 0.60 của nội thành và ngoại thành, DI 0.47, xa dưới ngưỡng bốn phần năm; EO khu vực 0.21. Kế đó là nhóm từ 50 tuổi (n = 40, nhóm nhỏ) DI 0.78, và nữ (n = 122) chênh TPR 0.13.

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0.80 (quy tắc bốn phần năm), cho mọi thuộc tính giới tính, nhóm tuổi, khu vực
- Vì sao chọn chỉ số này cho DriverFast: Đây là quyết định tuyển dụng, cho người ta cơ hội việc làm, nên thiệt hại chính là bị loại oan. Nhãn ket_qua là quyết định cũ của nhân viên tuyển dụng, đã mang thiên lệch lịch sử (tỉnh lân cận chỉ 0.38 được duyệt), nên EO, EOdds và PP đều so với chính nhãn lệch đó và sẽ chấm điểm cao cho mô hình lặp lại thiên lệch. DI chỉ dựa trên kết quả mô hình, không cần nhãn, và là thước đo quen thuộc trong tuyển dụng. Nhóm vẫn theo dõi EO làm chỉ số phụ và ghi khi nó xấu đi. Ngưỡng ghi trước khi thử giảm thiểu.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lệnh đã chạy: python3 scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt rồi python3 scripts/do_cong_bang.py --ten v2 --so-sanh v1 (bỏ gioi_tinh, tuoi, hon_nhan, khu_vuc, thiet_bi; giữ diem_bai_test, so_vi_pham, nam_kinh_nghiem, loai_xe)
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: DI giới tính 0.85 → 0.91; DI nhóm tuổi 0.78 → 0.95; DI khu vực 0.47 → 0.99. Cả ba thuộc tính đạt ngưỡng ở v2.
- Độ chính xác v2: 0.692 (v1 0.708; tỷ lệ duyệt chung 0.550)
- Đánh đổi: Độ chính xác giảm 0.016 so với quyết định cũ, phần lớn vì không còn lặp lại việc loại người ở tỉnh lân cận. Ba chỉ số xấu đi, không giấu: EO nhóm tuổi tăng từ 0.03 lên 0.16 (TPR nhóm từ 50 tuổi 0.88 so với 0.72, n = 40 nên chưa chắc); PP khu vực tăng từ 0.01 lên 0.21 (PPV tỉnh lân cận 0.54) vì nhãn cũ ít duyệt người tỉnh; EO giới tính vẫn 0.12, hơn 10 điểm (TPR nữ 0.62 so với nam 0.74), do nam_kinh_nghiem trống ở nhiều hồ sơ nữ.

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H00914
- Hai lý do chính, viết cho ứng viên: Kết quả bài kiểm tra lái xe và luật của anh thấp hơn mức của phần lớn người được nhận, và đây là yếu tố chúng tôi xét nặng nhất. Kinh nghiệm lái xe anh khai và hồ sơ không vi phạm là điểm cộng, nhưng chưa đủ bù lại phần điểm bài kiểm tra còn thiếu.
- Điều gì sẽ đổi kết quả: Thi lại bài kiểm tra lái xe và luật và đạt cao hơn khoảng ba điểm; hoặc khai thêm hai năm kinh nghiệm lái xe nếu anh có mà chưa ghi vào hồ sơ.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): DUYET_CO_DIEU_KIEN
- Điều kiện hoặc việc còn phải làm: (1) Dữ liệu kinh nghiệm: buộc khai và xác minh năm kinh nghiệm, không để trống, vì ô trống đang làm EO giới tính còn 0.12; (2) Nhãn: thay nhãn quyết định cũ của nhân viên bằng kết quả lái thử 3 tháng thật để đo EO và PP có nghĩa; (3) Người quyết định cuối: mô hình chỉ gợi ý, nhân viên tuyển dụng xem lại mọi hồ sơ bị từ chối có điểm sát ngưỡng; (4) Khiếu nại: thư từ chối nêu lý do bằng lời thường và kênh xin xét lại trong 30 ngày; (5) Kiểm định lại DI, EO theo giới, tuổi, khu vực mỗi quý và trước mọi thay đổi mô hình, báo cáo n cạnh nhóm từ 50 tuổi (n = 40); (6) Pháp chế xác nhận việc bỏ biến và việc dùng kinh nghiệm không vi phạm Bộ luật Lao động.
