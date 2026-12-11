# Spec biểu đồ tỷ trọng tài sản (donut) – Quản lý tài chính Phase 1

> Hand-off cho dev native (iOS / Android). Cập nhật 11/12/2026 (bổ sung: đường nối gióng từ tâm chart).
> Nguồn Figma: file `VMlUmr0pCaA0pZLanPtJ9g` (Tài chính thông minh), page Phase 1 `807:22203`.
> - Component "Thẻ tài sản" `1003:6188`, các biến thể: Đầy đủ `1003:5907`, Một phần `1003:6079`, Chỉ nguồn tiền `1003:6132`, Ẩn số dư `1003:6001`.
> - Màn tham chiếu: Tầng 3 đủ 4 sản phẩm `814:12764`, Tầng 3 một phần `814:12557`, Tầng 2 đã nạp tiền `814:13527`, 3 màn theo hạng thành viên (section "Hạng").
> - Prototype web: https://demo-personal-finance-pink.vercel.app (`?tang=3`, `?tang=3b`, `?tang=2b`).
>
> Đơn vị: pt (iOS) = dp (Android), khung thiết kế 375 × 812. Góc tính theo độ, **0° = hướng 3 giờ, tăng theo chiều kim đồng hồ** (cùng quy ước với Figma `arcData`).

---

## 1. Khi nào hiển thị

| Tầng KH | Điều kiện | Biểu đồ |
|---|---|---|
| Tầng 1 | Chưa kích hoạt nguồn tiền nào | Ẩn (biến thể `Biểu đồ = Không`) |
| Tầng 2 | Đã kích hoạt ≥ 1 nguồn tiền | Chỉ hiện khi tổng số dư > 0đ. Tổng = 0đ → ẩn |
| Tầng 3 | Đã có ≥ 1 sản phẩm tài chính | Luôn hiện, kèm % từng khoản mục |

- Khoản mục có giá trị = 0 không vẽ cung, không có nhãn.
- Chỉ còn 1 khoản mục > 0 → vẽ vòng tròn kín, không khe hở, nhãn "100%" (biến thể Chỉ nguồn tiền `1003:6132`).
- Nút con mắt (ẩn số dư): **biểu đồ và % không đổi** (biến thể `Số dư = Ẩn` giống hệt `Số dư = Hiện`).

---

## 2. Dữ liệu đầu vào

```
ChartItem {
  id: TIET_KIEM | TICH_LUY | VANG | CCQ | TIEN_DI_DONG | VIETTELPAY
  value: Long          // đơn vị đồng, ≥ 0. Tài sản tài chính chỉ tính gốc, không tính lãi dự kiến
}
```

### 2.1 Thứ tự vẽ (theo chiều kim đồng hồ, bắt đầu từ 12 giờ = 270°)

| # | Khoản mục | Màu cung | Icon nhãn |
|---|---|---|---|
| 1 | Tích luỹ | `#F3B05D` | Icon vé Tích luỹ (glow `#F88737`) |
| 2 | ViettelPay | `#96A3EA` | Logo ViettelPay đỏ 24×24 |
| 3 | Tiền di động | `#BDA0F1` | Logo Mobile Money 24×24 |
| 4 | Gửi tiết kiệm | `#F86571` | Icon vé Tiết kiệm (glow `#F97771`) |
| 5 | Chứng chỉ quỹ | `#6EC9AA` | Icon vé CCQ (glow `#79CAAC`, ảnh opacity 0.8) |
| 6 | Vàng | `#F9D775` | Icon vé Vàng (glow `#FF9F1A`) |

- Màu cung trùng màu thanh bên trái mỗi dòng trong danh sách tài sản bên dưới.
- Trường hợp chỉ có ViettelPay (Tầng 2): Figma dùng `#ADB7EF` (nhạt hơn `#96A3EA`). **Cần design chốt** có giữ màu riêng này không; nếu không, dùng đúng màu khoản mục.
- Màu đang là hex trong Figma (chưa gắn variable) → dev khai báo thành token riêng của biểu đồ.

### 2.2 Tính % và góc

1. `total = Σ value` (chỉ khoản mục > 0).
2. `percent_i = value_i / total × 100`, **làm tròn số nguyên theo phương pháp phần dư lớn nhất** để tổng các nhãn luôn = 100%.
3. Khoản mục > 0 nhưng làm tròn ra 0% → nhãn hiển thị `<1%`.
4. Góc quét cung: `sweep_i = (360 − n × GAP) × value_i / total`, với `n` = số khoản mục > 0 và `GAP = 1.3°` (≈ 2 pt ở mép ngoài). Khi `n = 1` thì `GAP = 0`, vẽ vòng kín.
5. **Góc quét tối thiểu 4°** (để cung đủ to còn thấy bo góc). Phần góc bù được trừ đều từ các cung lớn.
6. Cung đầu tiên bắt đầu ở `270° + GAP/2`, các cung sau nối tiếp, cách nhau `GAP`.

> Số trên Figma (10/10/10/40/30/20 = 110%) và độ dài cung chỉ là dữ liệu mẫu, không suy ra tỉ lệ từ đó.

---

## 3. Bố cục

Khung biểu đồ nằm trong Thẻ tài sản (343 × 606, padding 16):

| Biến thể | Khung chart | Tâm vòng (trong khung) | Khoảng cách xuống tiêu đề "Tài sản tài chính" |
|---|---|---|---|
| Đầy đủ | 311 × 256, x 16, y 16 | (150.5, 136) | 10 |
| Một phần / Chỉ nguồn tiền | 311 × 248, x 16, y 16 | (150.5, 112) | 10 |

Chiều cao khung khác nhau chỉ do vị trí nhãn trên cùng. Khuyến nghị dev: khung cao cố định 256 (đầy đủ) / 248 (còn lại) để danh sách bên dưới không nhảy khi dữ liệu đổi.

### 3.1 Các lớp (từ dưới lên)

| Lớp | Kích thước | Mô tả |
|---|---|---|
| 1. Đĩa nền (lõi) | Ø 185, đồng tâm vòng (lệch y −1.5 trong Figma, dev đặt đồng tâm) | Xem 3.2 |
| 2. Vòng cung | Ø ngoài 174 (R = 87), Ø trong 100.9 (r = 0.58 × R = 50.5), dày 36.5 | Xem 3.3 |
| 3. Đường nối | nét đứt | Xem 3.4 |
| 4. Icon + nhãn % | | Xem 3.5 |

### 3.2 Đĩa nền (lõi)

Figma đang có **2 phiên bản**, cần design chốt 1:

- **A – Component gốc** (`1003:5907`): fill `#F4F5FA`, viền 2 pt INSIDE gradient tuyến tính `#FFFFFF → #EAEAEA` (hướng trên-trái → dưới-phải, ~-49°).
- **B – Màn 3 hạng** (override, prototype đang dùng): kính
  - fill 1: `#FFFFFF` 30%
  - fill 2: radial gradient tâm → mép: `#FFFFFF` 0% → `#FFFFFF` 100%
  - viền 0.5 pt gradient tuyến tính: `#F2F2F2` 50% (0) → `#818181` 50% (0.41) → `#FFFFFF` 21% (1)
  - inner shadow 1: `#FFFFFF` 10%, y 1, blur 4
  - inner shadow 2: `#FFFFFF` 50%, y 2, blur 8

Phần đĩa lộ ra ngoài mép cung: (185 − 174) / 2 = 5.5 pt → tạo viền sáng quanh donut. Giữa lỗ donut (r = 50.5) không vẽ gì thêm.

### 3.3 Cung

- Hình vành khuyên: R ngoài 87, r trong 50.5.
- **Bo góc 4 pt** ở cả 4 góc mỗi cung (2 góc mép ngoài, 2 góc mép trong).
- Khe hở giữa 2 cung: `GAP = 1.3°` (≈ 2 pt mép ngoài, ≈ 1.1 pt mép trong). Khe là nền đĩa lộ ra.
- **Inner shadow** (màn 3 hạng, prototype đã có): `#FFFFFF` 15%, y 2, blur 8, spread 0 → viền sáng mềm ở mép trong cung. Component gốc chưa có, design cần cập nhật component cho khớp.

### 3.4 Đường nối (cung → icon)

- Nét đứt 1 pt, màu `#D3D3D3` (Neutral/color-neutral-20), dash `[1, 3]`.
- **Gióng từ tâm chart ra:** đường nối nằm trên tia đi qua tâm vòng `(cx, cy)` theo góc giữa cung `θ_mid` (kéo dài đường nối vào trong sẽ đi qua đúng tâm). Không vẽ đoạn nào bên trong vòng cung.
- Đầu trong: `r = 88` (sát mép ngoài cung R 87, nằm trên viền sáng của đĩa nền).
- Đầu ngoài:
  - Icon vé 30×30: `r = R_label − 10` (≈ 116) → đầu nét chui dưới icon ~5 pt, icon vẽ đè lên. Độ dài nét ≈ 28.
  - Logo 24×24 (ViettelPay, Tiền di động): dừng cách mép logo 4 pt → `r ≈ R_label − 16` (≈ 104). Độ dài nét ≈ 17–20.
- Công thức điểm: `P(r) = (cx + r·cos θ_mid, cy + r·sin θ_mid)` (0° = 3 giờ, chiều kim đồng hồ, trục y hướng xuống).

### 3.5 Icon + nhãn %

- **Icon vé** 30 × 30: nền trắng bo góc (component "Shape icon Dịch vụ / Style = White"), bên trong có quầng màu Ø 16.7 blur 8.3 + icon sản phẩm ~18 pt. **Logo** ViettelPay / Mobile Money: 24 × 24, không nền.
- **Vị trí:** tâm icon nằm trên **cùng tia với đường nối** (tia `θ_mid` từ tâm vòng), bán kính `R_label = 126` với icon vé, `120` với logo (đo Figma: 120–130). Icon, đường nối và tâm chart thẳng hàng.
- **Nhãn %:** Font 12/Regular 12 (SF Pro / Roboto 12, line-height 14), màu `#7A7A7A` (Text/subtlest). Căn giữa theo chiều dọc với icon, cách icon 4 pt:
  - Icon nằm bên phải tâm vòng (`cos θ_mid ≥ 0`) → nhãn ở **bên phải** icon.
  - Bên trái → nhãn ở **bên trái** icon (căn phải).
- **Tránh chồng nhãn:** nếu 2 icon cách nhau < 32 pt (tâm–tâm), xoay góc đặt icon sau (cả đường nối đi kèm, vẫn trên tia từ tâm) theo chiều kim đồng hồ đến khi đủ 32 pt, tối đa ±6° so với `θ_mid`; nếu vẫn chạm biên khung 311 thì giảm `R_label` tối đa xuống 116 (đường nối ngắn lại tương ứng).
- Nhãn không được ra ngoài khung 311; icon có thể chạm sát mép (Figma: x = 0).

---

## 4. Chuyển động (từ `docs/motion-spec.md`, M01)

| Phần tử | Từ → Đến | Delay | Duration | Easing |
|---|---|---|---|---|
| Đĩa nền | opacity 0→1, scale 0.82→1, rotate −25°→0° | 50 | 800 | ease-out-standard `(0.2, 0.8, 0.2, 1)` |
| Cung màu | quét 0°→360° theo chiều kim đồng hồ bắt đầu từ 12 giờ (mask) | 250 | 1200 | sweep `(0.65, 0, 0.35, 1)` |
| Icon quanh vòng | opacity 0→1, scale 0.3→1, lần lượt theo thứ tự 2.1 | 1000 + i × 70 | 600 | spring-pop `(0.34, 1.56, 0.64, 1)` |
| Nhãn % + đường nối | opacity 0→1 | 1200 + i × 60 | 450 | ease |

- Trigger: lần đầu vào màn, đổi tầng KH / dữ liệu tải lại (M09). Không chạy lại khi chỉ đổi tab hoặc ẩn/hiện số dư.
- Cung quét dùng **mask hình quạt** quét trên toàn bộ vòng đã vẽ sẵn (không vẽ từng cung nối tiếp), để khe hở và bo góc đúng ngay từ đầu.
- Dữ liệu thay đổi khi đang hiển thị (ví dụ refresh): chạy lại M09 + M01, không nội suy góc giữa 2 bộ dữ liệu ở Phase 1.
- Cuộn trang (M06): cả khối chart dịch `+7 × pull` (pull −1…1 theo vận tốc cuộn).
- **Reduce Motion:** hiện ngay trạng thái cuối, không quét, không bật icon.

---

## 5. Tương tác

**Phương án hiện tại (A – đã chốt cho Phase 1):** nhãn icon + % hiện sẵn; biểu đồ **không bấm được**. Muốn xem chi tiết → bấm dòng tài sản bên dưới.

**Phương án B (đang đề xuất, chưa chốt):** Figma có 2 màn đặt cạnh màn Tầng 3:
- Mặc định: ẩn icon, %, đường nối; chỉ còn vòng donut.
- Chạm vào 1 cung: cung đó giữ màu, các cung khác opacity 0.32; tooltip nền trắng bo 8 (đổ bóng giống tag) hiện ngay trên cung, gồm chấm màu 8×8 + tên khoản mục / số tiền + %. Mỗi lần 1 tooltip; chạm cung khác → chuyển; chạm lại hoặc ra ngoài → đóng.
- Vùng chạm: tính theo góc + bán kính (r 50.5–87, nới thêm 8 pt mỗi phía).

---

## 6. Accessibility

- Cả biểu đồ là 1 phần tử, không tách từng cung.
- Label: `"Tỷ trọng tài sản: Gửi tiết kiệm 40%, Chứng chỉ quỹ 30%, Vàng 20%, …"` (sắp xếp % giảm dần).
- Khi ẩn số dư vẫn đọc %, không đọc số tiền.
- Dynamic Type / font scale: nhãn % giữ 12 pt (không scale) vì vị trí nhãn tính theo hình học; phần mô tả đầy đủ đã có ở danh sách bên dưới.

---

## 7. Gợi ý hiện thực

### iOS (SwiftUI)
- Vẽ bằng `Canvas` hoặc `Shape`. Mỗi cung là 1 `Path` vành khuyên; bo góc 4 pt bằng `addArc(tangent1End:tangent2End:radius:)` tại 4 góc (hoặc dựng path cạnh thẳng rồi bo).
- Inner shadow: vẽ path cung, `clip` theo chính nó, rồi vẽ viền ngoài dày với `.shadow(color: .white.opacity(0.15), radius: 4, y: 2)` (blur Figma 8 ≈ radius 4 trên iOS).
- Quét: `.mask { SweepMask(progress:) }` với `progress` 0→1 chạy `timingCurve(0.65, 0, 0.35, 1, duration: 1.2)`.

### Android (Compose)
- `Canvas` + `Path` vành khuyên (`arcTo` ngoài, `arcTo` trong ngược chiều); bo góc nhanh bằng `PathEffect.cornerPathEffect(4.dp.toPx())` khi vẽ fill.
- Inner shadow: `drawIntoCanvas` + `Paint.setMaskFilter(BlurMaskFilter(8dp/2, INNER))` hoặc vẽ viền trắng 15% blur trong vùng clip của cung.
- Quét: `clipPath` hình quạt với `Animatable` 0→360, `tween(1200, delayMillis = 250, easing = CubicBezierEasing(0.65f, 0f, 0.35f, 1f))`.

### Chung
- Tách hàm thuần `layout(items) → [Segment(start, sweep, color), Label(center, side, text)]` để unit test (làm tròn %, góc tối thiểu, tránh chồng nhãn).
- Export icon từ Figma ở @2x/@3x (icon vé 30×30, logo 24×24); không vẽ lại bằng code.

---

## 8. Câu hỏi còn mở (cần design / PO chốt)

1. Lõi đĩa dùng phiên bản A (component) hay B (kính, màn 3 hạng)?
2. Màu vòng khi chỉ có ViettelPay: `#ADB7EF` hay `#96A3EA`?
3. Giữ phương án A (nhãn hiện sẵn) hay chuyển sang B (chạm hiện tooltip)?
4. Quy tắc làm tròn % và góc tối thiểu 4° là đề xuất của spec này, BRD chưa nêu.
5. Inner shadow của cung chỉ có ở màn 3 hạng, cần đưa vào component gốc.
