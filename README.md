# 🚻 Smart Public Restroom IoT Controller (PCB Hardware)

![EDA Tool](https://img.shields.io/badge/EDA-Altium%20Designer%2024-A5915F?style=flat-square)
![MCU](https://img.shields.io/badge/MCU-STM32F405VGT6%20(LQFP100)-03234B?style=flat-square)
![PCB Stackup](https://img.shields.io/badge/PCB-4--Layer%20(198.9%20%C3%97%20143.7%20mm)-2EA44F?style=flat-square)
![DRC](https://img.shields.io/badge/DRC-0%20Violations-brightgreen?style=flat-square)
![Connectivity](https://img.shields.io/badge/Connectivity-4G%20LTE%20%7C%20Ethernet%20%7C%20RS485%20%7C%20USB--C-007ACC?style=flat-square)

Bo mạch điều khiển trung tâm công nghiệp (**Industrial IoT Main Controller Board**) dành cho hệ thống **Nhà Vệ Sinh Công Cộng Thông Minh (Smart Public Restroom)**. Dự án được thiết kế hoàn chỉnh theo cấu trúc phân cấp (**Hierarchical Schematic**) và mạch in **4 lớp** trên **Altium Designer**, tích hợp giám sát môi trường (khí NH₃/H₂S qua RS-485 cách ly), đếm lượt người/trạng thái buồng (16 ngõ vào quang cách ly), điều khiển chấp hành quạt hút/van xả/cửa/đèn/khử mùi (12 ngõ ra cách ly), giám sát nguồn & UPS (5 kênh ADC) cùng kết nối kép **4G LTE Cat.1 + Ethernet W5500**.

---

## ✨ Tính năng phần cứng nổi bật

- **Vi điều khiển trung tâm:** `STM32F405VGT6` (ARM Cortex-M4F @ 168 MHz, 1 MB Flash, 192 KB RAM, LQFP-100), thạch anh ngoại HSE `8 MHz` & LSE `32.768 kHz` cho RTC, hỗ trợ ngoại vi RTC `DS3231` qua I²C.
- **Nguồn công nghiệp & Bảo vệ đa tầng (`24V DC` -> `5V` / `3.3V`):**
  - Cầu chì tự phục hồi PTC (`MF-MSMF020/60-2`), Diode Schottky chống ngược cực (`MBRS360T3G`), TVS chống sét lan truyền/đột biến áp (`SMBJ5.0A`).
  - Mạch hạ áp xung `LM2596DSADJG` kết hợp cuộn cảm bọc từ (`SDS127H` / `SRR4028-101Y`) và hệ tụ Low-ESR `Panasonic EEE-FK` (`470µF`, `330µF`, `100µF`), ổn áp tuyến tính `NCP1117ST33T3G` cấp nguồn sạch `3.3V` cho MCU & truyền thông.
- **16 Ngõ vào số cách ly quang (`DI1` – `DI16`):**
  - Cách ly hoàn toàn miền công nghiệp `24V` với miền vi điều khiển `3.3V` bằng Optocoupler `FOD814` / `FOD817S` (nhận cảm biến hiện diện, công tắc cửa, nút nhấn khẩn cấp SOS, phao mức nước/dung dịch...).
- **12 Ngõ ra điều khiển tải cách ly (`DO1` – `DO12`):**
  - Cấu hình cách ly quang `FOD817` kích tầng MOSFET `BSS123` (có Zener `BZT52C12` ghim bảo vệ cực Gate `12V`) & Rơ-le `SRD-05VDC-SL-C` điều khiển van điện từ, quạt thông gió, đèn chiếu sáng, khóa cửa tự động, máy tạo Ozone/khử mùi, còi báo động.
- **5 Ngõ vào tương tự giám sát hệ thống (`AI1` – `AI5`):**
  - Đo dòng động cơ (`AI1`), giám sát sụt áp Bus `24V` (`AI2`), điện áp ắc-quy `UPS` (`AI3`) và 2 kênh dự phòng (`AI4`, `AI5`). Mọi kênh đều có lọc thông thấp RC (`1kΩ` + `100nF`) và cặp Diode Schottky kép `BAT54WS` ghim bảo vệ quá áp `24V` cho chân ADC của STM32.
- **Kết nối IoT kép (Dual Uplink) & Truyền thông trường:**
  - **4G LTE Cat.1:** Module `SIMCom A7670C-LAAE/LASS`, khe SIM 8 chân `GCT SIM7100` chống tĩnh điện `ESDA6V1W5` / `PESD0402`, đầu nối ăng-ten `Hirose U.FL`.
  - **Ethernet 10/100 Mbps:** Chip phần cứng TCP/IP `WIZnet W5500` (giao tiếp `SPI2` + thạch anh `25 MHz`), cổng RJ45 tích hợp biến áp cách ly `TMJDD111B083FC2A1D` (đi dây vi sai `100Ω` cân bằng chiều dài).
  - **RS-485 Cách ly hoàn toàn (Field Bus):** IC thu phát cách ly `TI ISO1410DWR` + nguồn cách ly DC-DC `Mornsun B0505S-1WR3L` + mảng Diode TVS chuyên dụng `Littelfuse SM712` đọc cảm biến khí độc NH₃, H₂S, nhiệt ẩm công nghiệp.
  - **USB Type-C Service / Debug:** Cổng `USB-C` (`GCT USB4805` kèm trở cấu hình CC `5.1kΩ`), chống tĩnh điện `USBLC6-2SC6` và cầu chuyển đổi `Silicon Labs CP2102N` phục vụ nạp cấu hình/log hiện trường.

---

## 🧩 Sơ đồ kiến trúc hệ thống

```mermaid
flowchart LR
    subgraph PWR["01. Khối Nguồn & Bảo Vệ"]
        VIN["24V DC / UPS"] --> FUSE["PTC + TVS + MBRS360"]
        FUSE --> BUCK["LM2596 Buck (5V / V_Int)"]
        BUCK --> LDO["NCP1117-3.3V"]
    end

    subgraph FIELD_IN["03 & 04. Cảm Biến Hiện Trường"]
        DI["16x Digital Input (24V)<br/>Cửa, SOS, Hiện diện, Phao"] --> OPTO_IN["Opto FOD814/817"]
        AI["5x Analog Monitor<br/>Dòng Motor, Áp 24V, UPS"] --> CLAMP["Chia áp + Lọc RC + BAT54WS"]
        GAS["Cảm biến khí NH3 / H2S<br/>Đồng hồ điện/nước"] --> RS485["ISO1410 + B0505S-1WR3L<br/>+ TVS SM712 (RS-485)"]
    end

    subgraph CORE["02. Trung Tâm Xử Lý"]
        MCU["STM32F405VGT6<br/>(ARM Cortex-M4F, LQFP-100)<br/>HSE 8MHz | LSE 32.768kHz | RTC I2C"]
    end

    subgraph FIELD_OUT["05. Cơ Cấu Chấp Hành"]
        OPTO_OUT["12x Digital Output<br/>FOD817 + BSS123 + Relay"] --> ACT["Quạt hút, Van xả, Đèn,<br/>Khóa cửa, Khử mùi, Còi"]
    end

    subgraph COMM["06 & 08. Kết Nối & Dịch Vụ"]
        LTE["4G LTE Cat.1<br/>SIMCom A7670C + SIM7100"]
        ETH["Ethernet 10/100M<br/>WIZnet W5500 + RJ45 MagJack"]
        USBC["USB Type-C Debug<br/>CP2102N + USBLC6-2"]
    end

    LDO --> MCU
    OPTO_IN --> MCU
    CLAMP --> MCU
    RS485 <-->|"USART3"| MCU
    MCU --> OPTO_OUT
    MCU <-->|"USART1"| LTE
    MCU <-->|"SPI2"| ETH
    MCU <-->|"USART2"| USBC
```

---

## 📂 Cấu trúc thư mục dự án

Dự án đã được chuẩn hóa gọn gàng, **tự chứa 100% thư viện linh kiện nội bộ (Self-contained)** và loại bỏ toàn bộ file tạm/lịch sử của Altium:

```text
Smart-Public-Restroom-PCB/
├── PCB_Project.PrjPcb               # File mở dự án chính trên Altium Designer
├── PCB_Project.PrjPcbStructure      # Cấu trúc cây phân cấp Schematic
├── PCB_Project.BomDoc               # Quản lý danh mục linh kiện (ActiveBOM)
├── PCB_Manufacturing.OutJob         # Cấu hình xuất hồ sơ gia công mạch in
│
├── Hardware/
│   ├── Schematics/                  # 13 bản vẽ nguyên lý phân cấp (.SchDoc)
│   ├── PCB/
│   │   └── PCB2.PcbDoc              # Layout PCB 4 lớp hoàn chỉnh (0 DRC Violations)
│   └── Libraries/
│       ├── Schematic/               # Toàn bộ thư viện ký hiệu nguyên lý (.SchLib)
│       └── Footprint/               # Toàn bộ 33 thư viện chân linh kiện & 3D STEP nhúng (.PcbLib)
│
├── Firmware_Config/
│   └── pinmap.ioc                   # Cấu hình chân STM32F405VGT6 trên STM32CubeMX
│
├── Manufacturing/                   # Hồ sơ xuất xưởng sẵn sàng đặt mạch (JLCPCB / PCBWay)
│   ├── Gerber_PCB2_Rev1.zip         # File nén Gerber X2 + NC Drill dùng để đặt mạch ngay
│   ├── GerberX2/                    # Các lớp đồng, phủ xanh, kem hàn, in lụa, viền mạch
│   ├── NC_Drill/                    # Dữ liệu khoan lỗ mạ, không mạ và phay rãnh
│   ├── Board_Stackup/               # Bảng phân lớp mạch in 4 lớp (PCB2.xls)
│   └── DRC_Report/                  # Báo cáo kiểm tra Design Rule Check (0 lỗi)
│
└── Docs/
    ├── Design_Notes/                # Thuyết minh tính toán nguyên lý & Checklist kỹ thuật
    │   └── HARDWARE_ARCHITECTURE.md # Tài liệu tổng hợp tính toán mạch & lưu ý trước sản xuất
    └── Datasheets/                  # Datasheet linh kiện phân loại theo 8 khối chức năng
```

---

## 📑 Danh sách trang nguyên lý (Hierarchical Schematics)

| Trang | Tên file | Khối chức năng | Linh kiện chính |
| :---: | :--- | :--- | :--- |
| **01** | `00_TOP_BOARD_IOT.SchDoc` | Sơ đồ khối tổng thể (Top Sheet) | Liên kết toàn bộ 12 trang mạch con |
| **02** | `01_POWER_PROTECTION.SchDoc` | Nguồn 24V & Bảo vệ đầu vào | `MF-MSMF020`, `SMBJ5.0A`, `MBRS360T3G`, `LM2596`, `NCP1117-3.3` |
| **03** | `02_MCU_CORE_LQFP100.SchDoc` | Vi điều khiển trung tâm & Debug | `STM32F405VGT6`, Thạch anh `8MHz` / `32.768kHz`, SWD, I²C RTC |
| **04–05** | `03` & `3.1_DIGITAL_INPUT_OPTO.SchDoc` | 16 Ngõ vào số cách ly quang (`DI1`–`DI16`) | `FOD814` / `FOD817S` |
| **06** | `04_ANALOG_INPUT_MONITOR.SchDoc` | 5 Kênh đo ADC & Giám sát nguồn (`AI1`–`AI5`) | `BAT54WS`, cầu chia áp `91kΩ/9.1kΩ`, lọc RC |
| **07–09** | `05`, `5.1`, `5.2_ACTUATOR_OUTPUT.SchDoc` | 12 Ngõ ra điều khiển tải (`DO1`–`DO12`) | `FOD817`, `BSS123`, `BZT52C12`, `SRD-05VDC-SL-C` |
| **10–11** | `06` & `6.1_NETWORK_COMMUNICATION.SchDoc` | Truyền thông 4G LTE & Ethernet | `A7670C`, `SIM7100`, `W5500`, `TMJDD111B083FC2A1D` |
| **12** | `07_RS485_FIELD_BUS.SchDoc` | Giao tiếp trường RS-485 cách ly | `ISO1410DWR`, `B0505S-1WR3L`, `SM712` |
| **13** | `08_USB_UART_SERVICE.SchDoc` | Cổng dịch vụ USB Type-C - UART | `USB4805-03-A`, `USBLC6-2SC6`, `CP2102N-A02-GQFN28` |

---

## 🛠️ Thông số kỹ thuật mạch in (PCB Specifications)

| Thông số | Giá trị thiết kế |
| :--- | :--- |
| **Phần mềm thiết kế** | Altium Designer 24.1.2 |
| **Kích thước bo mạch** | `198.88 mm × 143.72 mm` |
| **Số lớp mạch (Stackup)** | **4 lớp:** `Top Signal` -> `Internal Plane 1 (GND)` -> `Internal Plane 2 (POWER)` -> `Bottom Signal` |
| **Độ rộng đường mạch (Trace Width)** | Signal: `0.20 – 0.30 mm` (chuẩn `0.254 mm`, tối thiểu `0.15 mm`) · Power: `0.20 – 2.00 mm` |
| **Khoảng cách cách điện (Clearance)** | Tối thiểu `0.20 mm` (`~8 mil`) |
| **Cân bằng chiều dài (Length Matching)** | `LAN_100OHM`, `Diff_USB`, `Diff_USB_4G` (sai số `≤ 0.25 mm`) |
| **Kích thước lỗ khoan nhỏ nhất** | Via xuyên tâm `0.30 mm` (`12 mil`), tổng cộng `615` lỗ khoan (PTH/NPTH/Slot) |
| **Kiểm tra quy tắc thiết kế (DRC)** | **0 Violations / 0 Un-routed Nets** |

---

## 📌 Bảng phân bổ chân MCU (`STM32F405VGT6`)

Chi tiết đầy đủ nằm tại [`Firmware_Config/pinmap.ioc`](Firmware_Config/pinmap.ioc) (STM32CubeMX v6.18.1):

| Nhóm chức năng | Giao thức / Ngoại vi | Chân MCU (`STM32F405VGT6`) | Ghi chú |
| :--- | :--- | :--- | :--- |
| **4G LTE Modem (`A7670C`)** | `USART1` + GPIO | `PA9` (TX), `PA10` (RX), `PB12` (PWR_EN), `PD10` (PWRKEY), `PA8` (RESET) | Điều khiển nguồn & tập lệnh AT |
| **Ethernet (`W5500`)** | `SPI2` + EXTI | `PB13` (SCK), `PB14` (MISO), `PB15` (MOSI), `PA12` (CS), `PC9` (RSTn), `PD8` (INTn) | Ngắt sườn xuống `EXTI8` |
| **RS-485 Cách ly (`ISO1410`)** | `USART3` + GPIO | `PC10` (TX), `PD9` / `PC12`* (RX), `PC11` (DE/RE) | Xem lưu ý chân RX trong `HARDWARE_ARCHITECTURE.md` |
| **USB-C Debug (`CP2102N`)** | `USART2` | `PA2` (TX), `PA3` (RX) *(hoặc `PD12`/`PD13` bản cũ)* | Xem lưu ý đồng bộ net trong `HARDWARE_ARCHITECTURE.md` |
| **RTC Ngoại (`DS3231`)** | `I2C1` | `PB8` (SCL), `PB9` (SDA) | Kèm LSE `32.768 kHz` (`PC14`/`PC15`) |
| **Digital Inputs (`DI1`–`DI16`)** | `GPIO Input` | `PD0`–`PD7` (`DI1`–`DI8`), `PE0`–`PE6` (`DI9`–`DI15`), `PC13` (`DI16`) | Qua cách ly quang `FOD814/817` |
| **Actuator Outputs (`DO1`–`DO12`)** | `GPIO Output` | `PB2` (`DO1`), `PE7`–`PE15` (`DO2`–`DO10`), `PB10`–`PB11` (`DO11`–`DO12`) | Mặc định mức Thấp (`LOW`) khi khởi động |
| **Analog Monitor (`AI1`–`AI5`)** | `ADC1` (5 kênh) | `PB0` (Motor I), `PC5` (24V Bus), `PC4` (UPS Bat), `PA7` (`AI4`), `PA6` (`AI5`) | 12-bit ADC, `480 cycles` sampling |
| **Nạp & Gỡ lỗi (Debug)** | `SWD` + Status | `PA13` (SWDIO), `PA14` (SWCLK), `PB1` (Status LED Active-Low) | Thạch anh chính HSE `8 MHz` (`PH0`/`PH1`) |

> [!IMPORTANT]
> Trước khi gửi đặt mạch hàng loạt hoặc viết Firmware, vui lòng đọc kỹ mục **Checklist rà soát phần cứng (Hardware Review Notes)** trong [`Docs/Design_Notes/HARDWARE_ARCHITECTURE.md`](Docs/Design_Notes/HARDWARE_ARCHITECTURE.md).

---

## 🚀 Hướng dẫn sử dụng & Đặt mạch

### 1. Mở và chỉnh sửa thiết kế trên Altium Designer
1. Cài đặt **Altium Designer** (khuyến nghị phiên bản `21.x` – `24.x` trở lên).
2. Mở trực tiếp file [`PCB_Project.PrjPcb`](PCB_Project.PrjPcb) ở thư mục gốc.
3. Toàn bộ 13 trang Schematic, PCB 4 lớp và 39 thư viện `.SchLib` / `.PcbLib` đều được liên kết tương đối nội bộ — không cần cài đặt thêm thư viện ngoài.
4. Nhấn `Project -> Validate PCB Project PCB_Project.PrjPcb` để kiểm tra đồng bộ thiết kế.

### 2. Đặt gia công mạch in nhanh (JLCPCB / PCBWay / NextPCB)
- Sử dụng trực tiếp gói nén [`Manufacturing/Gerber_PCB2_Rev1.zip`](Manufacturing/Gerber_PCB2_Rev1.zip) tải lên trang đặt mạch.
- Chọn cấu hình: **4 Layers**, kích thước `198.9 × 143.7 mm`, độ dày phíp chuẩn `1.6 mm` FR-4, độ dày đồng `1 oz`, phủ xanh (Solder Mask) tùy chọn.
