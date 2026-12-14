# Nhật ký hỗ trợ AI

Ghi rõ việc nào AI làm, việc nào tôi làm, cách tự kiểm lại và các gợi ý từ AI đã bị từ chối.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn đề và chốt mô hình B2C (Trạm 1) | AI tóm tắt 4 đề, tôi chọn Bài A · Keeply và tự kiểm 3 câu hỏi mô hình | Đối chiếu trực tiếp với `docs/02-bon-de.md` và slide 27–31 deck Day 27; tự xác nhận 6 chỉ số B2C đủ theo trang 31 |
| Chọn 8 chỉ số và định nghĩa thẻ đèn (Trạm 2) | AI gợi ý khung thẻ đèn và phản biện định nghĩa, tôi chốt danh sách cuối | Từ chối gợi ý thêm chỉ số NPS và số lượt tải app (App Installs) vì không viết được cột `predicts` rõ độ trễ và dễ gây ảo giác tăng trưởng; tự kiểm lại mọi cột `not_counted` để không có định nghĩa đọc hai cách |
| Suy ngược ngưỡng TỰ TÍNH từ Khối 1 (Trạm 3) | Tôi xác định công thức lãi gộp, AI hỗ trợ diễn giải, tôi tự bấm máy tính kiểm lại từng bước | Tự bấm lại toàn bộ phép tính: lãi gộp `99.000 − 28.000 = 71.000đ`, LTV tối thiểu `3 × 420.000 = 1.260.000đ`, tuổi thọ `1.260.000 ÷ 71.000 ≈ 17,75 tháng`, churn tối đa `1 ÷ 17,75 ≈ 5,63%`; từ chối gợi ý đặt ngưỡng tròn 30% cho L2 và giữ nguyên nhãn `TỰ ĐO` chưa có mốc |
| Red-team 5 luật xử lý và guardrail (Trạm 4) | Tôi chọn 5 chỉ số và vế cấm, AI red-team false positive và gameability | Bổ sung điều kiện cỡ mẫu `VÀ` (`≥ 200 người` ở L1, `≥ 50 khách` ở L3, `≥ 300 tài khoản` ở O1) và cửa sổ `2 đợt / 2 tuần` để tránh báo động giả; giữ nguyên vế `KHÔNG THÌ` chặn phản xạ tăng giá đại trà và đổ thêm quảng cáo |
| Tô màu dashboard bằng Khối 2 và chốt luật chạy đầu tiên (Trạm 5) | Tôi đối chiếu Khối 2 theo đúng ngưỡng đã commit, AI hỗ trợ rà soát điều kiện từng luật | Tự kiểm lại phép tính Khối 2: `O3 = (9.000 × 2.500) ÷ (610 × 99.000) = 22.500.000 ÷ 60.390.000 ≈ 37,26%`; `L1` Đợt 3 `13 ÷ 20 = 65,0%` nhưng mới 1 đợt nên từ chối kích hoạt sớm Luật 1 và chốt Luật 2 chạy đầu tiên; chạy `scripts/kiem_nop_bai.py` và `scripts/tom_tat.py` để kiểm tra hình thức |
