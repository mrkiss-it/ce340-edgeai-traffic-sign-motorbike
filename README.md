# Hệ thống nhận diện biển báo giao thông đường bộ Việt Nam cho xe máy dựa trên Edge AI & TinyML

Đồ án môn học **CE340 — Trí tuệ nhân tạo cho Hệ thống nhúng** (Học kỳ 1, năm học 2026–2027)  
- **Nhóm thực hiện:** Nhóm 007 (5 thành viên) — Lớp `CE340.G12.LT.TTNT`  
- **Đơn vị đào tạo:** Khoa Khoa học Máy tính, Trường Đại học Công nghệ Thông tin (ĐHQG-HCM)  
- **Giảng viên hướng dẫn:** ThS. Phan Đình Duy (`duypd@uit.edu.vn`)  
- **Trạng thái:** Đã hoàn thành và bảo vệ đồ án cuối kỳ (`23/12/2026`)

---

## Tổng quan đề tài

Đề tài xây dựng hệ thống nhận diện biển báo giao thông Việt Nam (chuẩn **QCVN 41:2019/BGTVT**) dành cho xe máy, vận hành độc lập không cần kết nối mạng trên vi điều khiển **ESP32-S3-CAM (N16R8)** tích hợp cảm biến camera OV3660, màn hình OLED SH1106, đèn LED và còi buzzer cảnh báo.

### Kết quả chính

- **Phạm vi dữ liệu:** **10 lớp biển báo QCVN 41:2019/BGTVT** (`3.275` ảnh / `4.177` biển báo) và tập **ROI Classifier 11 lớp** (`ce340_roi_cls_v2`, `5.977` crop `128×128`, gồm 10 lớp biển + lớp `background`).
- **Mô hình triển khai chính trên ESP32-S3 (`MobileNetV2 α=0,50`, `128×128`, Full INT8):**
  - Dung lượng: `0,99 MB` (`1.038.768 B`, giảm `63,94%` so với FP32 `.tflite`), `6/6` toán tử tăng tốc **ESP-NN**.
  - Độ chính xác: Top-1 val `86,08%`, test đầy đủ `77,74%`, test sạch chống rò rỉ cảnh (7 lớp) `68,09%`, tập kiểm tra độc lập bên ngoài `78,41%` (`352` crop).
  - Hiệu năng trên bo thật ESP32-S3-CAM: suy luận `283,6 ms`, toàn luồng QVGA `301,7 ms` (`3,3 FPS`), Tensor Arena `396,6 KB` (PSRAM), chạy liên tục 30 phút ổn định (`42,8–45,8 °C`, `0` lỗi/reset).
- **Khảo sát tối ưu bổ sung trên bo thật:**
  - Nâng cấp `esp-nn 1.6.0`: `172,2 ms` (`5,59 FPS`).
  - Mô hình chưng cất tri thức (`Student KD α=0,35`, `64×64`): `40,2 ms` (`19,9 FPS`, `182 KB` SRAM).
- **Mô hình đối chứng trên máy chủ:** `YOLOv8n VR-TSD 640×640` (10 lớp) đạt `mAP@0.5 = 73,69%` trên tập test và `36,54%–57,13%` trên 4 kịch bản thời tiết tổng hợp (mưa, mờ chuyển động, che khuất, thiếu sáng).

---

## Tài liệu nộp & Liên kết tải dữ liệu

- **Báo cáo đồ án (PDF):** [`06_reports_slides/Báo cáo Đồ án CE340 Nhóm 007.pdf`](./06_reports_slides/B%C3%A1o%20c%C3%A1o%20%C4%90%E1%BB%93%20%C3%A1n%20CE340%20Nh%C3%B3m%20007.pdf)
- **Slide thuyết trình (PDF):** [`06_reports_slides/Slide Báo cáo Đồ án CE340 Nhóm 007.pdf`](./06_reports_slides/Slide%20B%C3%A1o%20c%C3%A1o%20%C4%90%E1%BB%93%20%C3%A1n%20CE340%20Nh%C3%B3m%20007.pdf)
- **Bộ dữ liệu ảnh, trọng số & Video demo (Google Drive):** xem chi tiết và mã kiểm tra SHA-256 trong [`01_dataset/LINK_TAI_DU_LIEU.txt`](./01_dataset/LINK_TAI_DU_LIEU.txt) ([Thư mục Google Drive gốc](https://drive.google.com/drive/folders/1k-8P05v1hL_P8UKHAhiTPTjO7y77EDRU?usp=sharing))

---

## Cấu trúc thư mục

```text
ce340-edgeai-traffic-sign-motorbike/
├── 01_dataset/               Chuẩn hóa nhãn, kiểm định rò rỉ cảnh (Issue #25), danh mục 10 lớp & link tải dữ liệu
├── 02_augmentation/          Script Albumentations giả lập 4 kịch bản thời tiết (mưa, mờ, che khuất, ban đêm)
├── 03_models_benchmark/      Huấn luyện & đánh giá YOLOv8n, YOLOv5u, MobileNetV2-SSD và ROI Classifier 11 lớp
├── 04_tinyml_optimization/   Cắt tỉa (Pruning), lượng tử hóa Full INT8, phân tích Pareto và file mô hình INT8 (.tflite/.h)
├── 05_firmware_esp32s3/      Phần cứng (BOM, sơ đồ đấu dây), firmware cảnh báo (traffic_sign_alert) & benchmark bo thật
├── 06_reports_slides/        Báo cáo đồ án (PDF), Slide bảo vệ (PDF), hình biểu đồ thực nghiệm & bảng truy vết số liệu
├── requirements.txt          Thư viện Python dùng chung
└── README.md                 Tài liệu tổng quan dự án
```

---

## Kiểm thử nhanh

```bash
pip install -r requirements.txt
pytest 01_dataset/tests 02_augmentation/tests 03_models_benchmark/tests 04_tinyml_optimization/tests 05_firmware_esp32s3/tools/tests 05_firmware_esp32s3/traffic_sign_alert/host_tests -q
python 05_firmware_esp32s3/tools/d8_roi_preflight.py
```

---

## Thành viên nhóm thực hiện

| STT | Họ và tên | MSSV | Vai trò |
| :-: | :--- | :-: | :--- |
| 1 | Trần Hoàng Hôn | `26410046` | Trưởng nhóm, ngoại vi (`OLED/Buzzer/LED`), tích hợp & tổng hợp báo cáo |
| 2 | Nguyễn Duy Khang | `26410055` | Thu thập, chuẩn hóa dữ liệu QCVN 41:2019 & tăng cường thời tiết |
| 3 | Phạm Thành Trung | `26410141` | Huấn luyện & đánh giá các mô hình Detection và ROI Classifier |
| 4 | Vũ Văn Duy | `26410031` | Phần cứng ESP32-S3-CAM, firmware TFLite Micro & đo thực tế trên bo |
| 5 | Hoàng Cao Sơn | `25730061` | Tối ưu hóa TinyML (Pruning, PTQ Full INT8 & phân tích Pareto) |
