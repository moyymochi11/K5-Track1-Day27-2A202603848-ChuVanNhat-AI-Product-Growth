# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Người dùng cá nhân tự cài app và tự bấm thanh toán gói tháng 99.000đ/tháng trực tiếp cho Keeply qua App Store / Google Play hoặc cổng thanh toán.
- Ai dùng: Chính người dùng cá nhân trả tiền (và người dùng gói miễn phí tối đa 3 cuộc họp/tháng) tự mở app ghi âm và xem biên bản họp hằng tuần; người trả tiền và người dùng là cùng một người.
- Chạm người dùng cuối: Không có trung gian, vì Keeply bán trực tiếp app cho cá nhân và chạm thẳng tới người dùng cuối qua giao diện app, thông báo đẩy, email và dữ liệu hành vi trong app.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ cá nhân tự trả gói tháng 99.000đ, chính họ là người mở app ghi biên bản họp mỗi tuần, và không có bên trung gian nên chúng tôi chạm trực tiếp người dùng cuối qua app và dữ liệu sử dụng của họ.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép đủ 6 chỉ số trong slide "Bộ chỉ số B2C" (trang 31) của deck Day 27:

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa ★ | Chưa đo được, làm được trong 2 tuần | Cần bảng cohort theo tuần đăng ký (D30 và D60) trong log sự kiện app; hết tháng đầu mới có D30, cần thêm 1 chu kỳ để kiểm tra đường giữ chân D30 → D60 đã phẳng chưa |
| % người mới làm được một việc có ích ngay ngày đầu | Đo được hôm nay | Bảng sự kiện sản phẩm (Product Analytics) trong app: đếm tài khoản tạo mới hoàn tất ghi và xuất ít nhất 1 biên bản họp thật trong 24 giờ đầu |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Đo được hôm nay | Khối 1 kinh tế đơn vị (top 10% người trả phí dùng nặng: 85.000đ/tháng; giá gói: 99.000đ/tháng) kết hợp log token/phút ASR+LLM theo user ID và hóa đơn nhà cung cấp AI |
| % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Phễu chuyển đổi giữa log đăng ký gói miễn phí (app analytics) và lịch sử giao dịch thành công trên cổng thanh toán / App Store / Google Play |
| Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | Sản phẩm mới vận hành tháng đầu nên chưa có cohort nào đủ 12 tháng để đo thực tế và chưa có mô hình dự báo giữ chân 12 tháng đã kiểm chứng |
| LTV / CAC · thời gian hoàn vốn (Day 24) | Đo được hôm nay | Tính từ Khối 1 (giá 99.000đ, chi phí AI TB 28.000đ, CAC 420.000đ) kết hợp báo cáo chi tiêu quảng cáo và tỷ lệ rời bỏ thực tế từ cổng thanh toán |
