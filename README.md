# Bo Mạch PCB ESP32 FreeRTOS IoT Gateway (Altium Designer & Gerber)

Thiết kế phần cứng bằng **Altium Designer** (`PCB_DATN.PrjPcb`) kèm bộ file **Gerber & NC Drill** hoàn chỉnh sẵn sàng đặt gia công cho bo mạch **ESP32 FreeRTOS IoT Gateway**.

---

## Thành phần & đặc điểm phần cứng chính

Dựa theo dữ liệu dự án Altium và nhật ký ECO (`Project Logs for PCB_DATN/`):

- **Khối ổn áp nguồn:**
  - Sử dụng IC ổn áp tuyến tính LDO `RT9193-33GB` (`U1`) và `AMS1117-3.3` (`U3`) cung cấp nguồn `3.3V` ổn định cho vi điều khiển và các module ngoại vi.
- **Khối cách ly & so sánh tín hiệu:**
  - Bộ ghép quang cách ly **Optocoupler** `PC817X2NIP1B` (`U5`) giúp cách ly tín hiệu điều khiển/ngõ vào công nghiệp.
  - IC so sánh kép `LM393AD` (`U2`) xử lý tín hiệu ngưỡng cảm biến.
- **Hệ thống header kết nối mở rộng:**
  - Trang bị các header chuẩn 2.54mm: `JP1` (1x6), `JP3` (1x2), `JP5` (1x4), `JP6` (1x3) phục vụ kết nối cảm biến, nạp firmware và giao tiếp ngoại vi.
- **Sẵn sàng sản xuất (CAM & Gerber):**
  - Có sẵn 2 bản layout (`PCB1.PcbDoc`, `PCB2.PcbDoc`), file kiểm tra CAM (`CAMtastic1.Cam`, `CAMtastic2.Cam`) và đầy đủ file Gerber/NC Drill của phiên bản `PCB2`.

---

## Cấu trúc thư mục

```text
bo-mach-pcb-esp32-freertos-iot-gateway-datn/
├── PCB_DATN.PrjPcb                 # File dự án chính Altium Designer
├── PCB_DATN.PrjPcbStructure        # Cấu trúc phân cấp tài liệu Altium
├── SheetPCB.SchDoc                 # Sơ đồ nguyên lý (Schematic)
├── PCB1.PcbDoc                     # Thiết kế PCB phiên bản 1
├── PCB2.PcbDoc                     # Thiết kế PCB phiên bản 2 (bản xuất Gerber)
├── PCB2.PcbLib                     # Thư viện footprint PCB của dự án
├── CAMtastic1.Cam / CAMtastic2.Cam # File kiểm tra Gerber CAMtastic
├── Gerber_Outputs/                 # Bộ file Gerber & NC Drill đã xuất sẵn
│   ├── PCB2.GTL / PCB2.GBL         # Lớp đồng Top / Bottom
│   ├── PCB2.GTS / PCB2.GBS         # Lớp phủ hàn Solder Mask Top / Bottom
│   ├── PCB2.GTO / PCB2.GBO         # Lớp in lụa Silkscreen Top / Bottom
│   ├── PCB2.GTP / PCB2.GBP         # Lớp kem hàn Paste Top / Bottom
│   ├── PCB2.GKO / PCB2.GM          # Viền bo (Keep-Out / Mechanical)
│   ├── PCB2-RoundHoles.TXT         # File khoan lỗ tròn (NC Drill)
│   ├── PCB2-SlotHoles.TXT          # File khoan lỗ rãnh (Slot Holes)
│   └── Status Report.Txt
├── Project Logs for PCB_DATN/      # Nhật ký ECO giữa Schematic và PCB
└── Project Outputs for PCB_DATN/   # Bản sao file xuất sản xuất từ Altium
```

---

## Hướng dẫn sử dụng

### 1. Chỉnh sửa thiết kế trong Altium Designer
1. Mở **Altium Designer** -> **File -> Open Project...** -> chọn `PCB_DATN.PrjPcb`.
2. Mở `SheetPCB.SchDoc` để xem/sửa nguyên lý và `PCB2.PcbDoc` để xem layout mạch in hoàn chỉnh.

### 2. Đặt gia công mạch (PCB Fabrication)
- Nén toàn bộ thư mục `Gerber_Outputs/` thành file `.zip` và tải trực tiếp lên hệ thống của nhà sản xuất PCB (JLCPCB, PCBWay, hoặc đơn vị gia công trong nước). Bộ file đã bao gồm đầy đủ các lớp đồng, solder mask, silkscreen, board outline (`.GKO`) và file khoan NC Drill (`PCB2-RoundHoles.TXT`, `PCB2-SlotHoles.TXT`).
