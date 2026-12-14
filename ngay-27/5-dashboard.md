# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). Đã tô màu theo đúng ngưỡng đã commit trước khi mở Khối 2.

- Sản phẩm: Keeply (App AI ghi biên bản họp cho cá nhân)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Độ phẳng đường giữ chân sau D30 · hiện 65,0% ở Đợt 3 (W6/W4 = 13 ÷ 20; Đợt 1 phẳng 94,6%, Đợt 2 94,1%) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Độ phẳng đường giữ chân sau D30 | 65,0% ở Đợt 3 (13 ÷ 20, W6/W4); Đợt 1: 94,6% (35 ÷ 37) | ≥ 94,4% / 91,5%–94,3% / < 91,5% | TỰ TÍNH | O2, G1 | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ kích hoạt ngày đầu (D1 Activation) | 34,0% (4.080 ÷ 12.000 · đang đo mốc nền) | chưa có mốc (đo 2 tuần) | TỰ ĐO | O1, L1 | XÁM |
| BÁO SỚM | L3 | Tỷ lệ chi phí AI nhóm dùng nặng / doanh thu | 85,9% (85.000đ ÷ 99.000đ · Khối 1) | < 30% / 30%–60% / > 60% | TỰ TÍNH | G1, G2 | ĐỎ |
| VẬN HÀNH | O1 | Tỷ lệ chuyển đổi miễn phí sang trả phí | 5,1% (Khối 2) | > 8,5% / 5,0%–8,5% / < 5,0% | NGÀNH | G2 | VÀNG |
| VẬN HÀNH | O2 | Tỷ lệ rời bỏ khách trả phí hằng tháng | Chưa có kỳ gia hạn tháng 2 | ≤ 5,6% / 5,7%–8,5% / > 8,5% | TỰ TÍNH | G1 | XÁM |
| VẬN HÀNH | O3 | Tỷ trọng chi phí AI gói miễn phí / doanh thu | 37,3% (9.000×2.500 ÷ 610×99.000) | ≤ 12% / 12,1%–25% / > 25% | TỰ TÍNH | G2 | ĐỎ |
| KẾT QUẢ | G1 | Tỷ số LTV / CAC | Chưa có churn trả phí tháng 2 | ≥ 3,0 / 2,0–2,9 / < 2,0 lần | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC (CAC Payback) | 5,92 tháng (420.000 ÷ 71.000 · chưa gồm free) | ≤ 6,0 / 6,1–9,0 / > 9,0 tháng | TỰ TÍNH | — | XANH |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 < 91,5% TRONG 2 đợt đăng ký liên tiếp VÀ mỗi đợt ≥ 200 người ở D30 THÌ đóng băng 100% quảng cáo 3 tuần, phỏng vấn 15 người rời bỏ và sửa luồng giữ chân KHÔNG THÌ không đổ thêm tiền quảng cáo để bù người rơi.
2. ⏹ NẾU L3 > 60% TRONG 2 tuần liên tiếp VÀ ≥ 50 khách trả phí THÌ giới hạn trần mức dùng công bằng (fair-use cap) cho gói 99.000đ và tách gói Pro cho nhóm dùng nặng KHÔNG THÌ không tăng giá gói 99.000đ cho toàn bộ 90% người dùng nhẹ.
3. ⏹ NẾU O1 < 5,0% TRONG 2 tuần liên tiếp VÀ ≥ 300 tài khoản miễn phí có biên bản thật/tuần THÌ ngừng mở rộng quảng cáo mới và chạy A/B test paywall sau cuộc họp thứ 3 KHÔNG THÌ không tung mã giảm giá sâu đại trà.
4. NẾU O2 > 8,5% TRONG 2 chu kỳ tháng liên tiếp VÀ ≥ 100 khách đến kỳ gia hạn THÌ gọi trực tiếp 20 khách vừa hủy và phát hành bản vá 2 lỗi biên bản lớn nhất trong 2 tuần KHÔNG THÌ không ẩn nút hủy hay làm khó thao tác hủy.
5. ⏹ NẾU O3 > 25% TRONG 2 tuần liên tiếp THÌ cắt giới hạn gói miễn phí từ 3 xuống 2 cuộc họp/tháng và chuyển gói miễn phí sang mô hình AI rẻ hơn KHÔNG THÌ không giữ giới hạn miễn phí rộng rãi chỉ để khoe lượt tải.

- GUARDRAIL: Khi đẩy O1 bằng cách siết gói miễn phí/paywall, L2 không được giảm quá 5 điểm % so với mốc nền và O2 không được vượt 8,5%; khi đổi mô hình AI rẻ hơn để kéo L3/O3, tỷ lệ biên bản bị báo lỗi không được tăng quá 10%.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2 (⏹), vì L3 đang là 85,9% (85.000đ ÷ 99.000đ > 60%) qua trọn 4 tuần tháng đầu trên 610 khách trả phí (≥ 50 khách), đủ toàn bộ vế NẾU–TRONG–VÀ (kế tiếp là Luật 5 vì O3 = 37,3% > 25%; riêng Luật 1 chưa chạy do mới có 1 đợt là Đợt 3 bị rơi, chưa đủ 2 đợt liên tiếp).

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 · Tỷ lệ kích hoạt ngày đầu (D1 Activation) | ≥ 30% tài khoản mới xuất ≥ 1 biên bản họp thật trong 24 giờ và chốt xong mốc nền 2 tuần | Báo cáo Product Analytics ngày 13/01/2027 + log phỏng vấn 15 người dùng mới | FIX: rút gọn luồng ghi âm đầu tiên từ 4 xuống 2 bước trong 30 ngày (chỉ FIX một lần) |
| Ngày 60 | L1 · Độ phẳng đường giữ chân sau D30 | ≥ 94,4% giữa W4 và W7 (rơi ≤ 5,6%/tháng) trên đợt sau khi siết tệp quảng cáo | Bảng cohort theo tuần (W0–W7) xuất từ analytics ngày 12/02/2027 cho ≥ 200 người/đợt | PIVOT: đổi người trả tiền từ cá nhân sang đội/doanh nghiệp nhỏ (B2B) hoặc tính tiền theo giờ ghi âm |
| Ngày 90 | O1 · Tỷ lệ chuyển đổi miễn phí sang trả phí | > 8,5% người dùng miễn phí có ≥ 1 biên bản thật trả phí trong 30 ngày | Báo cáo đối chiếu cổng thanh toán và Product Analytics ngày 14/03/2027 | KILL: dừng mô hình B2C freemium cá nhân và chuyển đội ngũ sang sản phẩm khác |

- KILL CRITERIA: Đến ngày 14/03/2027 (ngày 90), nếu đường giữ chân sau D30 (L1) của 2 đợt liên tiếp vẫn < 91,5% (rơi > 8,5%/tháng) hoặc tỷ lệ chuyển đổi miễn phí sang trả phí (O1) vẫn < 5,0% sau khi đã FIX một lần thì dừng hẳn mô hình B2C cá nhân Keeply.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Tỷ lệ kích hoạt ngày đầu (D1 Activation) | Đã có số tháng đầu (34,0%), cần hoàn tất đủ 2 chu kỳ tuần tách riêng cohort tuần để khóa mốc nền TỰ ĐO | 28/12/2026 |
| O2 · Tỷ lệ rời bỏ khách trả phí hằng tháng (Monthly Churn) | Cần hoàn tất chu kỳ gia hạn đầu tiên của 610 khách trả phí tháng 1 trên cổng thanh toán / App Store | 14/01/2027 |
| G1 · Tỷ số LTV / CAC | Cần số liệu Monthly Churn thực tế của khách trả phí (O2) từ kỳ gia hạn tháng 2 để tính LTV trên lãi gộp | 14/01/2027 |
