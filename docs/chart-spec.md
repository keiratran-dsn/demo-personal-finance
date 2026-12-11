# Spec biểu đồ tỷ trọng tài sản (donut) – Quản lý tài chính Phase 1

Bản chốt 11/12/2026 · Phương án A: nhãn đặt quanh vòng, khoản nhỏ dồn sát thì ẩn nhãn.

---

## 1. Khi nào hiển thị

| Tầng KH | Điều kiện | Biểu đồ |
|---|---|---|
| Tầng 1 | Chưa kích hoạt nguồn tiền nào | Ẩn (biến thể `Biểu đồ = Không`) |
| Tầng 2 | Đã kích hoạt ≥ 1 nguồn tiền | Chỉ hiện khi tổng số dư > 0đ. Tổng = 0đ → ẩn |
| Tầng 3 | Đã có ≥ 1 sản phẩm tài chính | Luôn hiện, kèm % từng khoản mục |

- Khoản mục có giá trị = 0 không vẽ cung, không có nhãn.
- Chỉ còn 1 khoản mục > 0 → vẽ vòng tròn kín, không khe hở, nhãn "100%" đặt ở góc 214° (biến thể Chỉ nguồn tiền `1003:6132`, xem 3.5.1).
- Nút con mắt (ẩn số dư): **biểu đồ và % không đổi** (biến thể `Số dư = Ẩn` giống hệt `Số dư = Hiện`).

---

## 2. Thứ tự, màu và cách tính %

### 2.1 Thứ tự vẽ (theo chiều kim đồng hồ, bắt đầu từ 12 giờ = 270°)

| # | Khoản mục | Màu cung | Icon nhãn |
|---|---|---|---|
| 1 | Tích luỹ | `#F3B05D` | Icon 30×30 |
| 2 | ViettelPay | `#96A3EA` | Logo 30×30 |
| 3 | Tiền di động | `#BDA0F1` | Logo 30×30 |
| 4 | Gửi tiết kiệm | `#F86571` | Icon 30×30 |
| 5 | Chứng chỉ quỹ | `#6EC9AA` | Icon 30×30 |
| 6 | Vàng | `#F9D775` | Icon 30×30 |

- Màu cung trùng màu thanh bên trái mỗi dòng trong danh sách tài sản bên dưới.
- Vòng kín 1 khoản mục (ví dụ chỉ có ViettelPay ở Tầng 2) dùng **đúng màu của khoản mục đó** (ViettelPay `#96A3EA`), không có màu riêng.
- Màu đang là hex trong Figma (chưa gắn variable) → dev khai báo thành token riêng của biểu đồ.

### 2.2 Tính % và góc

1. `total = Σ value` (chỉ khoản mục > 0).
2. `percent_i = value_i / total × 100` (số thực).
3. **Làm tròn % hiển thị – phương pháp phần dư lớn nhất.** Nếu làm tròn riêng từng số, tổng các nhãn có thể ra 99% hoặc 101%. Để tổng luôn đúng 100%:
   1. Lấy phần nguyên của từng %.
   2. Tính phần thiếu: `thiếu = 100 − Σ phần nguyên`.
   3. Cộng thêm 1% lần lượt cho các khoản mục có **phần thập phân lớn nhất** đến khi hết phần thiếu (bằng nhau thì ưu tiên khoản mục có giá trị lớn hơn).

   Ví dụ: 33,4% / 33,3% / 33,3%. Làm tròn riêng → 33 + 33 + 33 = 99%. Theo cách trên: phần nguyên 33 / 33 / 33, thiếu 1% → cộng cho khoản 33,4% (phần lẻ lớn nhất) → **34% / 33% / 33%**.
4. Khoản mục > 0 nhưng % thực < 0,5% → nhãn `<1%`, không tham gia bước cộng phần thiếu.
5. Góc quét cung tính theo **% thực (chưa làm tròn)**: `sweep_i = (360 − n × GAP) × value_i / total`, với `n` = số khoản mục > 0 và `GAP = 1.3°` (≈ 2 pt ở mép ngoài). Khi `n = 1` thì `GAP = 0`, vẽ vòng kín.
6. **Góc quét tối thiểu 4°** (để cung đủ to còn thấy). Cung nào < 4° thì nâng lên 4°; tổng phần góc bù được **chia đều** (không theo tỉ lệ) và trừ vào các cung còn lại > 4°. Nếu trừ xong có cung tụt dưới 4° thì lặp lại bước này với cung đó.
7. Cung đầu tiên bắt đầu ở `270° + GAP/2`, các cung sau nối tiếp, cách nhau `GAP`.

> Số trên Figma (10/10/10/40/30/20 = 120%) và độ dài cung chỉ là dữ liệu mẫu, không suy ra tỉ lệ từ đó.

---

## 3. Bố cục

Khung biểu đồ nằm trong Thẻ tài sản (343 × 606, padding 16):

| Khung chart | Tâm vòng (trong khung) | Khoảng cách xuống tiêu đề "Tài sản tài chính" |
|---|---|---|
| **311 × 256** cho mọi trường hợp, x 16, y 16 | **(150.5, 128)** – chính giữa khung | 10 |

- Một khung duy nhất, tâm nằm giữa → khoảng trống trên và dưới đĩa nền bằng nhau (35 pt), nhãn đặt được ở mọi hướng. Danh sách bên dưới không nhảy khi dữ liệu đổi.
- Lý do bỏ 2 khung cũ trong Figma: khung Một phần / Chỉ nguồn tiền 311 × 248 tâm (150.5, 112) chỉ còn 19 pt phía trên đĩa nền nên **không đặt được nhãn nào gần 12 giờ**; khung Đầy đủ 311 × 256 tâm (150.5, 136) chỉ còn 27 pt phía dưới nên **không đặt được nhãn ở 6 giờ**.
- **Figma cần cập nhật** theo mục này. Vị trí icon / nhãn trong Figma chỉ là minh hoạ với dữ liệu mẫu; dev đặt theo mục 3.5.1.

### 3.1 Các lớp (từ dưới lên)

| Lớp | Kích thước | Mô tả |
|---|---|---|
| 1. Đĩa nền (lõi) | Ø 186, đồng tâm vòng, cách mép ngoài cung đều **6 pt** mỗi phía | Xem 3.2 |
| 2. Vòng cung | Ø ngoài 174 (R = 87), Ø trong 100.9 (r = 0.58 × R = 50.5), dày 36.5 | Xem 3.3 |
| 3. Đường nối | nét đứt | Xem 3.4 |
| 4. Icon + nhãn % | | Xem 3.5 |

### 3.2 Đĩa nền (lõi)

Là **hình tròn nằm dưới vòng cung** (Ellipse 2110 trong component, Ø 186 = 174 + 2 × 6, đồng tâm vòng). Nó lộ ra ở 3 chỗ: viền sáng dày đều **6 pt** bao quanh mép ngoài donut, các khe hở giữa 2 cung, và lấp kín lỗ giữa donut.

- Fill `#F4F5FA`.
- Viền 2 pt INSIDE, gradient tuyến tính `#FFFFFF → #EAEAEA` (hướng trên-trái → dưới-phải, ~-49°).
- Không hiệu ứng khác. Giữa lỗ donut (r = 50.5) không vẽ gì thêm.

### 3.3 Cung

- Hình vành khuyên: R ngoài 87, r trong 50.5.
- **Bo góc 4 pt** ở cả 4 góc mỗi cung (2 góc mép ngoài, 2 góc mép trong).
- Cung hẹp không đủ chỗ cho 2 góc bo 4 pt thì giảm bán kính bo cho vừa (s = góc quét):
  - Mép ngoài: `c_ngoài = min(4, R·sin(s/2) / (1 + sin(s/2)))`
  - Mép trong: `c_trong = min(4, r·sin(s/2) / (1 − sin(s/2)))`
  - Ví dụ cung 4°: mép ngoài vẫn ≈ 2,9 pt, mép trong ≈ 1,8 pt.
- Khe hở giữa 2 cung: `GAP = 1.3°` (≈ 2 pt mép ngoài, ≈ 1.1 pt mép trong). Khe là nền đĩa lộ ra.
- Màu đặc, **không inner shadow**, không gradient, không đổ bóng.

### 3.4 Đường nối (cung → icon)

- Nét đứt 1 pt, màu `#D3D3D3` (Neutral/color-neutral-20), dash `[1, 3]`, **đầu nét tròn (round cap)**. Đầu tròn cộng thêm 0,5 pt mỗi phía nên nhìn thấy là chấm tròn dài 2 pt, cách nhau 2 pt. Đầu vuông (butt) sẽ ra chấm 1 pt thưa và nhạt hơn Figma.
  - iOS: `StrokeStyle(lineWidth: 1, lineCap: .round, dash: [1, 3])`. Android: `Paint.Cap.ROUND` + `DashPathEffect(floatArrayOf(1f, 3f), 0f)` (đơn vị dp → px).
- **Đầu trong** luôn ở giữa cung: `A = P(88, θ_mid)` (sát mép ngoài cung R 87, nằm trên viền sáng 6 pt của đĩa nền).
- **Đầu ngoài** nằm trên đoạn thẳng từ `A` tới tâm icon `C`, cách `C` một khoảng: **10 pt** với icon (đầu nét chui dưới icon ~5 pt, icon vẽ đè lên), **15 pt** với logo ViettelPay / Tiền di động (dừng ở mép logo).
- Khi icon không phải dời (φ = θ_mid, xem 3.5) thì `A`, `C` và tâm vòng thẳng hàng → đường nối **gióng thẳng từ tâm ra**, đúng như Figma. Chỉ nhãn bị dời mới có đường nối hơi xiên.
- Công thức điểm: `P(r, θ) = (cx + r·cos θ, cy + r·sin θ)` (0° = 3 giờ, chiều kim đồng hồ, trục y hướng xuống).

### 3.5 Icon + nhãn %

- **Icon / logo:** export nguyên khối từ Figma (@2x/@3x), không vẽ lại. Kích thước đặt: tất cả icon và logo đều 30 × 30.
- **Nhãn %:** Font 12/Regular 12 (SF Pro / Roboto 12, line-height 14), màu `#7A7A7A` (Text/subtlest). Căn giữa theo chiều dọc với icon, cách icon 4 pt:
  - Icon nằm bên phải tâm vòng (`cos φ ≥ 0`) → nhãn ở **bên phải** icon.
  - Bên trái → nhãn ở **bên trái** icon (căn phải).
- **Khối nhãn** = icon 30 × 30 + khoảng 4 + chữ % (rộng đo theo font thật). Đây là đơn vị dùng để kiểm tra va chạm.

#### 3.5.1 Cách đặt nhãn (chốt 11/12, áp dụng cho mọi bộ dữ liệu)

Mỗi khoản mục có góc đặt `φ` (ban đầu `φ = θ_mid`) và bán kính `R`. Tâm icon `C = P(R, φ)`.

1. **Bán kính ưu tiên:** `R_pref = 126` với icon, `120` với logo (đo Figma: 120–130).
2. **Chọn R tại góc φ:** dò `R` từ `R_pref` giảm dần mỗi 0,5 pt, tối đa xuống 100; lấy giá trị **đầu tiên** thoả cả 2 điều kiện:
   - (a) Khối nhãn nằm trọn trong khung 311 × 256 (được chạm mép).
   - (b) Icon và chữ cách đĩa nền ≥ 2 pt: khoảng cách từ tâm vòng tới hình chữ nhật của icon và của chữ đều ≥ 95 (= 93 + 2).
   - Không có `R` nào thoả → góc φ **không đặt được**.
3. **Góc không đặt được** (thường gặp gần 3 giờ / 9 giờ vì chữ nằm ngang chạm mép, hoặc sát mép trên/dưới): dời `φ` tới góc đặt được gần nhất, dò lần lượt +0,5°, −0,5°, +1°, −1°, …
4. **Gỡ chạm nhẹ:** thứ tự nhãn cố định theo thứ tự cung (theo `θ_mid`, chiều kim đồng hồ). Lặp lại cho mọi cặp nhãn: nếu 2 khối nhãn cách nhau < 4 pt thì nhãn đứng trước (theo thứ tự cung) dời **ngược** chiều kim đồng hồ 0,5°, nhãn đứng sau dời **cùng** chiều 0,5°, tính lại `R` theo bước 2. Dừng khi hết chạm hoặc không nhãn nào dời được nữa.
   - Mỗi nhãn lệch **tối đa ±10°** so với `θ_mid`.
   - Nhãn của cung lớn (quét ≥ 20°) không được ra khỏi cung của mình (chừa 2° mỗi đầu).
   - **Vẫn còn 2 khối nhãn chạm nhau → ẩn toàn bộ đường nối, icon và % của tất cả khoản mục** (chốt 11/12). Biểu đồ chỉ còn đĩa nền + vòng cung; số liệu đầy đủ đã có ở danh sách bên dưới. Đây là trường hợp các khoản nhỏ dồn sát nhau, icon có nguy cơ đè lên nhau.
5. **Một khoản mục (vòng kín):** không có θ_mid → đặt `φ = 214°` (góc trên trái, theo Figma), đầu trong đường nối `P(88, 214°)`.
6. Hàm thuần, không phụ thuộc màn hình: cùng dữ liệu + cùng độ rộng chữ → cùng kết quả trên iOS và Android.

Tóm tắt dạng giả mã:

```
for item in items:                       // bước 1–3
    φ = (n == 1) ? 214 : θ_mid
    (φ, R) = góc đặt được gần φ nhất, R = R lớn nhất ≤ R_pref thoả (a)(b)

repeat:                                  // bước 4
    moved = false
    for (a, c) in mọi cặp nhãn, a đứng trước c theo thứ tự cung:
        if khoảngCách(khối a, khối c) < 4:
            nếu dời được: φa -= 0.5 ; tính lại R ; moved = true
            nếu dời được: φc += 0.5 ; tính lại R ; moved = true
            // "dời được" = góc mới đặt được, |φ − θ_mid| ≤ 10°,
            //               cung ≥ 20° thì φ vẫn nằm trong cung (chừa 2°)
until not moved

hiệnNhãn = không còn cặp nào cách nhau < 4
```

> Kiểm chứng trên trang thử: 8 bộ dữ liệu mẫu và 3.000 bộ ngẫu nhiên. Khi nhãn hiện thì **không nhãn nào ra ngoài khung, không nhãn nào chồng nhau**, nhãn lệch tối đa 10° so với cung. Mọi case bị ẩn nhãn đều có khoản mục nhỏ hơn 1,3%. Ví dụ ẩn: Tích luỹ / ViettelPay / Tiền di động mỗi khoản 1%, Gửi tiết kiệm 97%. Ví dụ vẫn hiện: dữ liệu mẫu Figma (10/10/10/40/30/20), 6 khoản bằng nhau, vòng kín.

---

## 4. Chuyển động (từ `docs/motion-spec.md`, M01)

| Phần tử | Từ → Đến | Delay | Duration | Easing |
|---|---|---|---|---|
| Đĩa nền | opacity 0→1, scale 0.82→1, rotate −25°→0° | 50 | 800 | ease-out-standard `(0.2, 0.8, 0.2, 1)` |
| Cung màu | quét 0°→360° theo chiều kim đồng hồ bắt đầu từ 12 giờ (mask) | 250 | 1200 | sweep `(0.65, 0, 0.35, 1)` |
| Icon quanh vòng | opacity 0→1, scale 0.3→1, lần lượt theo thứ tự 2.1 | 1000 + i × 70 | 600 | spring-pop `(0.34, 1.56, 0.64, 1)` |
| Nhãn % + đường nối | opacity 0→1 | 1200 + i × 60 | 450 | ease |

- Trường hợp ẩn nhãn (mục 3.5.1 bước 4): chỉ chạy đĩa nền + cung quét, không có bước icon và nhãn.

- Trigger: lần đầu vào màn, đổi tầng KH / dữ liệu tải lại (M09). Không chạy lại khi chỉ đổi tab hoặc ẩn/hiện số dư.
- Cung quét dùng **mask hình quạt** quét trên toàn bộ vòng đã vẽ sẵn (không vẽ từng cung nối tiếp), để khe hở và bo góc đúng ngay từ đầu.
- Dữ liệu thay đổi khi đang hiển thị (ví dụ refresh): chạy lại M09 + M01, không nội suy góc giữa 2 bộ dữ liệu ở Phase 1.
- Cuộn trang (M06): cả khối chart dịch `+7 × pull` (pull −1…1 theo vận tốc cuộn).
- **Reduce Motion:** hiện ngay trạng thái cuối, không quét, không bật icon.

---

## 5. Tương tác

Đã chốt: nhãn icon + % **hiện sẵn** (trừ trường hợp ẩn toàn bộ nhãn ở mục 3.5.1 bước 4); biểu đồ **không bấm được**, không có tooltip. Muốn xem chi tiết → bấm dòng tài sản bên dưới.

---

## 6. Accessibility

- Cả biểu đồ là 1 phần tử, không tách từng cung.
- Label: `"Tỷ trọng tài sản: Gửi tiết kiệm 40%, Chứng chỉ quỹ 30%, Vàng 20%, …"` (sắp xếp % giảm dần).
- Khi ẩn số dư vẫn đọc %, không đọc số tiền.
- Khi ẩn toàn bộ nhãn trên hình (mục 3.5.1 bước 4), label đọc màn hình vẫn đọc đủ % từng khoản mục.
- Dynamic Type / font scale: nhãn % giữ 12 pt (không scale) vì vị trí nhãn tính theo hình học; phần mô tả đầy đủ đã có ở danh sách bên dưới.

---

## 7. Gợi ý hiện thực

### iOS (SwiftUI)
- Vẽ bằng `Canvas` hoặc `Shape`. Mỗi cung là 1 `Path` vành khuyên; bo góc 4 pt bằng `addArc(tangent1End:tangent2End:radius:)` tại 4 góc (hoặc dựng path cạnh thẳng rồi bo).
- Quét: `.mask { SweepMask(progress:) }` với `progress` 0→1 chạy `timingCurve(0.65, 0, 0.35, 1, duration: 1.2)`.

### Android (Compose)
- `Canvas` + `Path` vành khuyên (`arcTo` ngoài, `arcTo` trong ngược chiều); bo góc nhanh bằng `PathEffect.cornerPathEffect(4.dp.toPx())` khi vẽ fill.
- Quét: `clipPath` hình quạt với `Animatable` 0→360, `tween(1200, delayMillis = 250, easing = CubicBezierEasing(0.65f, 0f, 0.35f, 1f))`.

### Chung
- Tách hàm thuần `layout(items, textWidth) → { segments: [Segment(start, sweep, color, cornerOuter, cornerInner)], labels: [Label(φ, R, center, side, text)], connectors: [Connector(A, end)], showLabels }` để unit test (làm tròn %, góc tối thiểu, đặt nhãn 3.5.1).
- Bản tham chiếu chạy được: trang "Chart tài sản theo spec", chọn "A – Quanh vòng…" (hàm `layout`, `placeHide`). Bảng "Kết quả hàm layout()" trên trang có đủ số liệu để so với kết quả của app.

---

## 8. Đã chốt / còn mở

Đã chốt (11/12/2026):
- **Phương án A**: nhãn đặt quanh vòng theo mục 3.5.1. Phương án B (nhãn xếp cột trái/phải, chạm để highlight) đã thử trên trang tham chiếu, không chọn.
- Một khung 311 × 256, tâm (150.5, 128) cho mọi trường hợp (mục 3).
- Khoản nhỏ dồn sát (nhãn vẫn chạm sau khi lệch ±10°) → ẩn toàn bộ đường nối, icon và % (mục 3.5.1 bước 4).
- Vòng kín 1 khoản mục: dùng đúng màu khoản mục (ViettelPay `#96A3EA`), nhãn ở 214°.
- Icon và logo đều 30 × 30; đường nối nét đứt `[1, 3]` đầu tròn.
- Đĩa nền (lõi): `#F4F5FA` + viền gradient 2 pt, cách cung 6 pt.
- Cung màu đặc, không inner shadow.
- Biểu đồ không bấm được, không tooltip.

Figma cần cập nhật:
- Biến thể Một phần và Chỉ nguồn tiền: khung 248 → 256.
- Cả 3 biến thể có biểu đồ: tâm vòng về y = 128 (Đầy đủ đang 136, Một phần / Chỉ nguồn tiền đang 112).

Còn mở (spec đề xuất, BRD chưa nêu, cần PO xác nhận):
1. Làm tròn % theo phần dư lớn nhất (mục 2.2).
2. Góc quét tối thiểu 4° và nhãn `<1%`.
3. Khoản có % thực từ 0,5% đến dưới 1% có thể ra nhãn "0%" nếu không được cộng phần thiếu (ví dụ 0,6% khi các khoản khác có phần lẻ lớn hơn). Đề xuất: nhãn 0% hiển thị thành `<1%`.
