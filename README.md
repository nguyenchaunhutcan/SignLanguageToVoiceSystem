<div align="center">
  <h1>Sign Language to Voice</h1>
  <p><strong>Nhận diện ký hiệu tiếng Việt theo thời gian thực và phát âm kết quả.</strong></p>
  <p>
    <img alt="Python 3.10–3.11" src="https://img.shields.io/badge/Python-3.10%E2%80%933.11-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white">
    <img alt="MediaPipe Holistic" src="https://img.shields.io/badge/MediaPipe-Holistic-0097A7?style=flat-square">
    <img alt="PyTorch BiLSTM" src="https://img.shields.io/badge/PyTorch-BiLSTM-EE4C2C?style=flat-square&amp;logo=pytorch&amp;logoColor=white">
    <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-Web%20Studio-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white">
  </p>
  <img src="vslr-web/hero-sign.png" width="540" alt="Minh họa hai người giao tiếp bằng ngôn ngữ ký hiệu">
  <p>
    <a href="#khởi-động-nhanh">Khởi động nhanh</a> ·
    <a href="#cách-hệ-thống-hoạt-động">Kiến trúc</a> ·
    <a href="#cấu-trúc-repo">Mã nguồn</a> ·
    <a href="dataset/labels_v2_24.txt">24 ký hiệu</a>
  </p>
</div>

## Tổng quan

VSLR nhận diện **24 ký hiệu giao tiếp tiếng Việt** từ webcam hoặc video. Kết quả hiển thị dưới dạng văn bản và có thể phát thành tiếng bằng VieNeu-TTS. Web Studio cũng có từ điển video để xem mẫu và luyện từng ký hiệu.

| Chế độ | Bạn có thể làm gì |
| --- | --- |
| **Camera trực tiếp** | Theo dõi khung xương bàn tay và cơ thể, xem dự đoán Top-3 và phát âm các cụm đã nhận diện. |
| **Nhập video** | Chọn video từ máy hoặc lấy một clip mẫu để nhận diện. |
| **Từ điển** | Tra cứu 24 ký hiệu, phát chậm clip mẫu và mở hướng dẫn song song với camera. |

## Khởi động nhanh

Cần Windows 10/11, Git và Python 3.10 hoặc 3.11. Bật **Add Python to PATH** khi cài Python. Chế độ trực tiếp cần webcam.

```powershell
git clone https://github.com/nguyenchaunhutcan/SignLanguageToVoiceSystem.git
cd SignLanguageToVoiceSystem
.\CAI_DAT_MOI_TRUONG.bat
.\CHAY_WEB.bat
```

Mở Web Studio tại `http://localhost:8000`, chọn **Translate** rồi bật camera hoặc chuyển sang **Tải lên video**. Mô hình đi kèm repo.

- **Webcam OpenCV** · Chạy `.\CHAY_WEBCAM.bat`. Dùng `S` để phát âm, `C` để xóa câu, `Space` để chốt phân đoạn và `Q` hoặc `Esc` để thoát.
- **Lưu video** · Các trình khởi chạy có thể lưu clip dưới `videos/`. Trong Web Studio, dùng nút **Lưu video** để bật hoặc tắt. Có thể khởi động Web Studio với tính năng ghi tắt bằng `.\venv\Scripts\vslr-web.exe --no-record`.

## Cách hệ thống hoạt động

```mermaid
flowchart LR
    A["Webcam / video"] --> B["MediaPipe Holistic"]
    B --> C["Chuỗi đặc trưng<br/>60 khung × 203 chiều"]
    C --> D["PyTorch BiLSTM<br/>24 lớp ký hiệu"]
    D --> E["Văn bản tiếng Việt"]
    E --> F["Giọng nói"]
```

MediaPipe lấy tọa độ hai bàn tay và các điểm tư thế. Hệ thống chuẩn hóa chuỗi khung hình, phân loại từng đoạn ký hiệu bằng BiLSTM rồi ghép các nhãn đã nhận diện để hiển thị và phát âm. FastAPI phục vụ Web Studio và gửi kết quả nhận diện theo thời gian thực qua Server-Sent Events.

> Bản mẫu xử lý các ký hiệu riêng lẻ trong [bộ từ vựng cố định](dataset/labels_v2_24.txt). Chất lượng nhận diện phụ thuộc vào người ký, góc quay và khả năng quan sát rõ bàn tay.

## Cấu trúc repo

| Đường dẫn | Nội dung |
| --- | --- |
| [`vslr-web/`](vslr-web/) | Web Studio, từ điển và clip minh họa |
| [`src/prototype_3_gestures/`](src/prototype_3_gestures/) | Nhận diện camera, xử lý video, FastAPI và phát âm |
| [`src/prototype_3_gestures/vsl3/`](src/prototype_3_gestures/vsl3/) | Trích xuất đặc trưng, BiLSTM và chính sách từ chối |
| [`artifacts/`](artifacts/) | Trọng số V3 và nhãn của mô hình dùng bởi trình khởi chạy |
| [`models/`](models/) | Trọng số dự phòng và nhãn tương ứng |
| [`dataset/`](dataset/) | Danh sách nhãn và cấu hình thu thập dữ liệu |
| [`scripts/`](scripts/) · [`tests/`](tests/) | Công cụ xử lý dữ liệu, huấn luyện và mã kiểm thử |

## Ghi nhận

Phát triển từ dự án nghiên cứu VSLR của nhóm Đại học Cần Thơ. [Mã nguồn VSLR gốc tại phiên bản dùng cho repo này](https://github.com/nhuy2005-alexandors/VSLR-Project/tree/8ef82c3)
