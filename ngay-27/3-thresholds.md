# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Nguồn kinh tế đơn vị dùng để TỰ TÍNH: **Khối 1 · Bài A Keeply** (giá gói tháng 99.000đ · chi phí AI TB trả phí 28.000đ/tháng · chi phí AI top 10% dùng nặng 85.000đ/tháng · chi phí AI miễn phí 2.500đ/tháng · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng).

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Độ phẳng đường giữ chân sau D30 | ≥ 94,4% (rơi ≤ 5,6%) | 91,5%–94,3% (rơi 5,7%–8,5%) | < 91,5% (rơi > 8,5%) | TỰ TÍNH: xem phép tính L1 | Suy trực tiếp từ trần churn 5,6%/tháng để đạt LTV/CAC ≥ 3: sau D30 đường giữ chân phải giữ ≥ 94,4% mỗi tháng thì mới có LTV bền vững. |
| L2 | Tỷ lệ kích hoạt ngày đầu (D1 Activation) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ tuần từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Không có chuẩn ngành chung cho sản phẩm ghi biên bản họp cá nhân nên cần đo đủ 2 chu kỳ tuần đầu để chốt mốc nền thay vì đoán. |
| L3 | Tỷ lệ chi phí AI nhóm dùng nặng / doanh thu | < 30% | 30%–60% | > 60% | TỰ TÍNH: xem phép tính L3 | Mức trần chi phí AI bình quân để hoàn vốn ≤ 6 tháng là 29,3% doanh thu, còn vượt 60% khiến nhóm dùng nặng ăn mỏng biên dưới 40% và kéo vỡ lãi gộp toàn đội. |
| O1 | Tỷ lệ chuyển đổi miễn phí sang trả phí | > 8,5% | 5,0%–8,5% | < 5,0% | NGÀNH: RevenueCat State of Subscription Apps 2026 (03/2026, deck Day 27 trang 4 & 31) · kiểm tra 14/12/2026 | 8,5% là trung vị chuyển đổi dùng thử sang trả tiền của các app có AI trên 115.000 app, còn dưới 5% là dưới cả mặt bằng app không có AI (5,6%). |
| O2 | Tỷ lệ rời bỏ khách trả phí hằng tháng (Monthly Churn) | ≤ 5,6% | 5,7%–8,5% | > 8,5% | TỰ TÍNH: xem phép tính O2 | Với lãi gộp 71.000đ/tháng và CAC 420.000đ, churn phải ≤ 5,6% mới đạt LTV/CAC ≥ 3 và vượt 8,5% thì LTV/CAC rơi xuống dưới 2. |
| O3 | Tỷ trọng chi phí AI gói miễn phí / doanh thu | ≤ 12% | 12,1%–25% | > 25% | TỰ TÍNH: xem phép tính O3 | Giữ chi phí AI nuôi người miễn phí ≤ 12% giúp lãi gộp thực vẫn ≥ 60% doanh thu, còn vượt 25% sẽ đẩy hoàn vốn thực lên quá 9 tháng. |
| G1 | Tỷ số LTV / CAC | ≥ 3,0 lần | 2,0–2,9 lần | < 2,0 lần | TỰ TÍNH: xem phép tính G1 | Khối 1 đặt mục tiêu LTV/CAC ≥ 3 để đủ biên trang trải chi phí cố định và tăng trưởng, còn dưới 2 lần là ngưỡng rủi ro không bền vững. |
| G2 | Thời gian hoàn vốn CAC (CAC Payback) | ≤ 6,0 tháng | 6,1–9,0 tháng | > 9,0 tháng | TỰ TÍNH: xem phép tính G2 | Khối 1 đặt mục tiêu hoàn vốn ≤ 6 tháng (hiện tính được 5,92 tháng, rất sát trần), vượt 9 tháng sẽ giam dòng tiền quá lâu với gói B2C trả theo tháng. |

## Phép tính TỰ TÍNH

### L1

- Từ Khối 1: giá gói = 99.000đ, chi phí AI trung bình mỗi người trả phí = 28.000đ → Lãi gộp/khách/tháng = 99.000 − 28.000 = 71.000đ.
- Để đạt mục tiêu LTV/CAC ≥ 3 với CAC = 420.000đ: LTV tối thiểu = 3 × 420.000 = 1.260.000đ → số tháng giữ chân TB ≥ 1.260.000 ÷ 71.000 ≈ 17,75 tháng → tỷ lệ rơi tối đa mỗi tháng = 1 ÷ 17,75 ≈ 5,63% → giữ lại hằng tháng sau D30 ≥ 100% − 5,6% = 94,4% (mức Xanh).
- Nếu LTV/CAC tụt dưới 2 (LTV < 840.000đ): số tháng giữ chân TB < 840.000 ÷ 71.000 ≈ 11,83 tháng → tỷ lệ rơi > 1 ÷ 11,83 ≈ 8,45% → giữ lại sau D30 < 100% − 8,5% = 91,5% (mức Đỏ).

### L3

- Từ Khối 1: CAC = 420.000đ, mục tiêu hoàn vốn ≤ 6 tháng → lãi gộp bình quân tối thiểu = 420.000 ÷ 6 = 70.000đ/tháng → chi phí AI bình quân tối đa = 99.000 − 70.000 = 29.000đ/tháng.
- Tỷ lệ chi phí AI trần so với doanh thu = 29.000 ÷ 99.000 ≈ 29,3% ≈ 30% (mức Xanh: < 30%, tức < 29.700đ/người).
- Hiện tại nhóm 10% dùng nặng ở Khối 1 tốn 85.000đ → 85.000 ÷ 99.000 ≈ 85,9% doanh thu (lãi gộp chỉ còn 99.000 − 85.000 = 14.000đ). Nếu nhóm nặng vượt 60% doanh thu (> 59.400đ/người, lãi gộp < 39.600đ), biên an toàn bị phá vỡ và kéo chi phí AI bình quân vượt trần 29.000đ (mức Đỏ: > 60%).

### O2

- Lãi gộp/khách trả phí/tháng (Khối 1) = 99.000 − 28.000 = 71.000đ.
- Để đạt LTV/CAC ≥ 3 với CAC = 420.000đ: LTV ≥ 3 × 420.000 = 1.260.000đ → tuổi thọ khách ≥ 1.260.000 ÷ 71.000 ≈ 17,75 tháng → Monthly Churn ≤ 1 ÷ 17,75 ≈ 5,63% ≈ 5,6% (mức Xanh).
- Nếu LTV/CAC < 2 (LTV < 840.000đ): tuổi thọ khách < 840.000 ÷ 71.000 ≈ 11,83 tháng → Monthly Churn > 1 ÷ 11,83 ≈ 8,45% ≈ 8,5% (mức Đỏ).

### O3

- Lãi gộp trên 1 khách trả phí trước chi phí người dùng miễn phí (Khối 1) = 99.000 − 28.000 = 71.000đ (71,7% doanh thu).
- Để sau khi gánh chi phí AI miễn phí (2.500đ/người/tháng), lãi gộp thực vẫn giữ ≥ 60% doanh thu (≥ 59.400đ/khách trả phí): chi phí AI miễn phí tối đa trên mỗi khách trả phí = 71.000 − 59.400 = 11.600đ → 11.600 ÷ 99.000 ≈ 11,7% ≈ 12% doanh thu (mức Xanh: ≤ 12%, tương đương ≤ 4,6 người dùng miễn phí trên 1 khách trả phí).
- Nếu chi phí AI miễn phí vượt 25% doanh thu (> 24.750đ/khách trả phí, tức ~10 người dùng miễn phí/1 khách trả phí): lãi gộp thực tụt xuống < 71.000 − 24.750 = 46.250đ → thời gian hoàn vốn thực = 420.000 ÷ 46.250 ≈ 9,08 tháng (vượt ngưỡng đỏ 9 tháng của G2; mức Đỏ: > 25%).

### G1

- Từ Khối 1: CAC = 420.000đ, lãi gộp/tháng = 99.000 − 28.000 = 71.000đ, mục tiêu công ty LTV/CAC ≥ 3 → mức Xanh ≥ 3,0 lần (LTV ≥ 1.260.000đ).
- Ngưỡng Đỏ < 2,0 lần (LTV < 840.000đ): lãi gộp vòng đời chỉ còn gấp đôi chi phí quảng cáo, không đủ bù chi phí đội ngũ và vận hành cố định.

### G2

- Từ Khối 1: CAC = 420.000đ, lãi gộp/khách/tháng = 99.000 − 28.000 = 71.000đ → Hoàn vốn hiện tại = 420.000 ÷ 71.000 ≈ 5,92 tháng.
- Khối 1 đặt mục tiêu hoàn vốn ≤ 6 tháng → mức Xanh ≤ 6,0 tháng; mức Vàng 6,1–9,0 tháng; mức Đỏ > 9,0 tháng (khi lãi gộp thực tụt xuống < 420.000 ÷ 9 = 46.667đ/tháng).
