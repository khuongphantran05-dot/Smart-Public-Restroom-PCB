# 📘 Thuyết Minh Thiết Kế Phần Cứng & Lưu Ý Kỹ Thuật (Hardware Architecture & Errata)

Tài liệu này tổng hợp toàn bộ cơ sở tính toán linh kiện, nguyên lý bảo vệ công nghiệp và các lưu ý kiểm tra cuối cùng trước khi sản xuất loạt (EVT/DVT) của dự án **Smart Public Restroom IoT Controller**.

---

## 1. Khối Đo Tương Tự & Bảo Vệ Quá Áp (`04_ANALOG_INPUT_MONITOR`)

### 1.1. Các kênh đo trực tiếp (`AI1`, `AI4`, `AI5`)
- **Mạch lọc thông thấp & đệm lấy mẫu RC (`R = 1 kΩ`, `C = 100 nF`):**
  - Bộ ADC của `STM32F405` yêu cầu trở kháng nguồn thấp (`< 10 kΩ`) và tụ bù ngoài lớn hơn nhiều lần tụ Sample-and-Hold nội (`~pF`) để không sụt áp khi chuyển mạch lấy mẫu. Giá trị `100 nF` lớn hơn `> 10.000` lần tụ lấy mẫu nội.
- **Mạch ghim áp bảo vệ bằng Diode Schottky kép (`BAT54WS`):**
  - `BAT54WS` có dòng tải liên tục `If(max) = 200 mA` và sụt áp thuận rất thấp `Vf ≈ 0.3 V`.
  - Khi xảy ra sự cố đấu nhầm dây `24V` vào chân tín hiệu cảm biến: nhánh trên của `BAT54WS` dẫn, ghim điện áp tại chân MCU ở mức `3.3V + 0.3V = 3.6V` (nằm trong ngưỡng chịu đựng an toàn của chân STM32).
  - Điện trở hạn dòng `1 kΩ` giới hạn dòng xả sự cố ở mức:
    `I_fault = (24V - 3.6V) / 1 kΩ = 20.4 mA << 200 mA (If_max)` -> bảo vệ an toàn cho cả MCU và `BAT54WS`.

### 1.2. Các kênh đo điện áp cao qua cầu chia áp (`AI2 - 24V Bus`, `AI3 - UPS Battery`)
- Cầu chia áp `91 kΩ` / `9.1 kΩ` tạo tỷ lệ chia `1 / 11`:
  - Khi Bus đạt `24V`: `V_adc = 24V × (9.1 / 100.1) ≈ 2.18V` (nằm gọn trong dải đo `0 – 3.3V` với biên độ dự phòng vọt áp lên tới `36V`).
- Phía sau cầu chia vẫn bố trí mắt lọc `1 kΩ + 100 nF` và cặp ghim áp `BAT54WS`.

---

## 2. Khối Ngõ Ra Chấp Hành Cách Ly (`05_ACTUATOR_OUTPUT`)

- **Cách ly quang (`FOD817`):**
  - Chân GPIO `3.3V` kích LED của Opto qua điện trở `470 Ω`:
    `I_F = (3.3V - 1.2V) / 470 Ω ≈ 4.47 mA` (đảm bảo bão hòa Transistor quang ổn định, tiết kiệm dòng cho MCU).
- **Mạch kích cực Gate & Bảo vệ Zener (`BSS123` + `BZT52C12`):**
  - Cầu phân áp `10 kΩ / 10 kΩ` từ nguồn `24V` cấp `V_GS ≈ 12V` khi Opto dẫn (vượt xa `V_GS(th) ≈ 2V` để `BSS123` dẫn bão hòa hoàn toàn, đồng thời thấp hơn giới hạn `V_GS(max) = ±20V`).
  - Diode Zener `BZT52C12` (`12V`) mắc song song cực Gate-Source ghim cứng các xung gai trên đường `24V`, chống đánh thủng lớp oxit cực Gate.
- **Tính toán suy giảm công suất theo nhiệt độ (Thermal Derating cho `BSS123` vỏ SOT-23):**
  - Với `T_J(max) = 150 °C`, `R_θJA = 350 °C/W`, tại nhiệt độ môi trường mùa hè `T_A = 38 °C`:
    `P_D(max @ 38°C) = (150 - 38) / 350 = 0.32 W`.
  - Công suất tiêu tán thực tế trên MOSFET khi đóng tải đèn báo / cuộn hút rơ-le (`~18–50 mA`) chỉ khoảng `~2–15 mW << 0.32 W` (biên độ an toàn nhiệt rất lớn).

---

## 3. Khối Dịch Vụ USB Type-C sang UART (`08_USB_UART_SERVICE`)

- **Cấu hình UFP chuẩn USB Type-C (`GCT USB4805`):**
  - Hai điện trở `5.1 kΩ` kéo độc lập `CC1` và `CC2` xuống `GND` để định danh thiết bị nhận nguồn `5V` (**Upstream Facing Port**), đảm bảo tương thích với cả cáp `USB-A to C` lẫn cáp `USB-C to C` có chip E-Marker.
- **Chống phóng tĩnh điện tốc độ cao (`USBLC6-2SC6`):**
  - Điện dung ký sinh siêu nhỏ (`~1.2 pF`) bảo vệ đường vi sai `D+` / `D-` và `VBUS` trước xung ESD tiếp xúc tay người mà không làm suy hao mắt tín hiệu USB 2.0 Full-Speed.
- **Cầu giao tiếp `CP2102N-A02-GQFN28`:**
  - Tích hợp sẵn trở phối hợp đường dây USB nội, sử dụng chân cảm nhận `VBUS` để kích hoạt nhận diện cổng COM ảo trên máy tính.

---

## 4. ⚠️ Checklist Rà Soát Kỹ Thuật Trước Khi Đặt Mạch / Hàn Linh Kiện (Hardware Errata)

Khi mở thiết kế để xuất bản Revision tiếp theo hoặc nạp Firmware, cần lưu ý 3 điểm kỹ thuật quan trọng đã ghi nhận trong quá trình thiết kế:

1. **Diode dập xung ngược (Flyback / Freewheeling Diode) tại ngõ ra tải cảm (`DOx`):**
   - Với các kênh `DO` dùng MOSFET `BSS123` kéo trực tiếp cuộn dây Rơ-le `24V` ngoài hoặc van điện từ, **bắt buộc** phải có Diode dập xung ngược (`1N4148W` / `SS14` / `M7`: Anode nối `Drain`/`DOx`, Cathode nối `+24V_FIELD`) để triệt tiêu sức điện động cảm ứng ngược khi ngắt tải, tránh đánh thủng `V_DS(max) = 100V` của `BSS123`.
2. **Giá trị tụ lọc RC khối Analog Input (`04_ANALOG_INPUT_MONITOR`):**
   - Đảm bảo BOM lắp ráp thực tế dùng tụ gốm **`100 nF` (`0.1 µF`)**, không nhầm với ký hiệu gõ nhầm `100mF` trên nhãn chữ cũ (nếu lắp tụ lớn sẽ gây hằng số thời gian trễ $\tau = R \cdot C$ quá lớn làm chậm đáp ứng ADC).
3. **Đồng bộ ánh xạ chân UART giữa bản mạch hiện tại và `pinmap.ioc`:**
   - Theo ghi chú trong `Firmware_Config/pinmap.ioc`:
     - Trên bản vẽ nguyên lý/PCB hiện hữu: `CP2102N` đang nối vật lý vào `PD12` / `PD13` và chân `R` (RX) của `ISO1410` (RS-485) nối vào `PC12`; header `J3` nối `PC6` / `PD14` / `PD15`.
     - Để dùng phần cứng `USART2` (`PA2`/`PA3`) cho `CP2102N` và `USART3_RX` (`PD9`) cho `ISO1410` theo cấu hình chuẩn STM32CubeMX, cần câu dây nhảy (bodge wire) trên bản mẫu hiện tại hoặc cập nhật đường mạch trước khi đặt sản xuất Revision mới.
