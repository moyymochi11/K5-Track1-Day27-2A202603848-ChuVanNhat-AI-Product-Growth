# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 (độ phẳng đường giữ chân từ D30 sang D60) < 91,5% (tức vẫn rơi > 8,5%/tháng sau D30)
- TRONG: 2 đợt đăng ký liên tiếp
- VÀ: mỗi đợt có ≥ 200 người dùng hoạt động ở D30
- THÌ: Đóng băng 100% ngân sách quảng cáo kéo khách mới trong 3 tuần, phỏng vấn 15 người rời bỏ sau D30 và dồn đội sản phẩm sửa luồng giữ chân
- KHÔNG THÌ: Không đổ thêm tiền quảng cáo để bù lượng người rời bỏ

## Luật 2 · L3 ⏹
- NẾU: L3 (chi phí AI của top 10% người trả phí dùng nặng ÷ 99.000đ) > 60% (> 59.400đ/người/tháng)
- TRONG: 2 tuần liên tiếp (quy đổi tháng)
- VÀ: có ≥ 50 khách trả phí đang hoạt động
- THÌ: Ngừng cấp mức dùng không giới hạn cho gói 99.000đ (áp fair-use cap theo số giờ ghi âm/tháng) và tách gói Pro giá cao hơn cho nhóm dùng nặng
- KHÔNG THÌ: Không tăng giá gói 99.000đ cho toàn bộ 90% người dùng nhẹ để bù lỗ cho nhóm dùng nặng

## Luật 3 · O1 ⏹
- NẾU: O1 (tỷ lệ chuyển đổi miễn phí sang trả phí) < 5,0%
- TRONG: 2 tuần liên tiếp
- VÀ: có ≥ 300 tài khoản miễn phí hoàn tất ít nhất 1 biên bản thật mỗi tuần
- THÌ: Ngừng mở rộng chiến dịch quảng cáo mới, rà lại điểm khóa tính năng sau cuộc họp thứ 3 và chạy 1 thử nghiệm A/B màn hình nâng cấp trong tuần tới
- KHÔNG THÌ: Không tung mã giảm giá sâu đại trà để ép chuyển đổi vì sẽ kéo dài thời gian hoàn vốn CAC

## Luật 4 · O2
- NẾU: O2 (tỷ lệ rời bỏ khách trả phí hằng tháng) > 8,5%
- TRONG: 2 chu kỳ tháng liên tiếp (hoặc 4 tuần liên tiếp có tỷ lệ hủy quy đổi tháng > 8,5%)
- VÀ: có ≥ 100 khách trả phí đến kỳ gia hạn
- THÌ: Gọi trực tiếp cho 20 khách vừa bấm hủy trong 7 ngày gần nhất, phân loại 2 lỗi biên bản lớn nhất và phát hành bản vá trong 2 tuần
- KHÔNG THÌ: Không ẩn nút hủy gói hay làm phức tạp thao tác hủy để làm đẹp số churn trên báo cáo

## Luật 5 · O3 ⏹
- NẾU: O3 (tỷ trọng chi phí AI gói miễn phí ÷ doanh thu trả phí) > 25%
- TRONG: 2 tuần liên tiếp (quy đổi tháng)
- THÌ: Cắt giới hạn gói miễn phí từ 3 xuống 2 cuộc họp/tháng và chuyển gói miễn phí sang mô hình AI chi phí thấp hơn để kéo tỷ trọng về ≤ 12%
- KHÔNG THÌ: Không giữ nguyên giới hạn miễn phí rộng rãi chỉ để tăng lượt tải và khoe số người dùng miễn phí

## Guardrail

- Khi đẩy O1 (tỷ lệ chuyển đổi miễn phí sang trả phí) lên bằng cách siết giới hạn gói miễn phí hoặc chỉnh paywall, L2 (tỷ lệ kích hoạt ngày đầu D1) không được giảm quá 5 điểm % so với mốc nền và O2 (Monthly Churn) không được vượt 8,5%; vượt mức này thì thay đổi không tính là thắng và phải hoàn tác.
- Khi kéo giảm L3 hoặc O3 bằng cách đổi sang mô hình AI rẻ hơn, tỷ lệ biên bản bị người dùng báo lỗi hoặc phải sửa tay nặng không được tăng quá 10% so với tuần trước; vượt thì dừng chuyển mô hình ngay.
