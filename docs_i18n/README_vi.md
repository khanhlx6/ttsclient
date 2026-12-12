[日本語](/README.md) / [English](/docs_i18n/README_en.md) / [Tiếng Việt](/docs_i18n/README_vi.md)

# TTSClient

Phần mềm chuyển văn bản thành giọng nói (TTS). Dự án dự kiến hỗ trợ nhiều mô hình AI; hiện tại hỗ trợ [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) v2 và v3.

**Lưu ý:** Bản dịch giao diện sang tiếng Việt không đồng nghĩa với việc mô hình TTS hỗ trợ tạo giọng nói tiếng Việt. Các ngôn ngữ tạo giọng nói phụ thuộc vào mô hình và phiên bản GPT-SoVITS sử dụng.

## Ví dụ

- [Giọng nữ](https://github.com/user-attachments/assets/d6b94c39-b2d3-478a-bc79-29d00f85e1a0)
- [Đa ngôn ngữ](https://github.com/user-attachments/assets/e02e7df3-89bf-485a-9aed-b654eed4ff2a)
- [Video chi tiết](https://youtu.be/Fy7qifNB5T0)

## Tính năng mới

- **v1.0.21:** Có thể tải mẫu [Zundamon](https://github.com/zunzun999/zundamon-speech-webui) từ zundamon-speech-webui.
- **v1.0.20:** Hỗ trợ điều chỉnh ngữ điệu GPT-SoVITS.
- **v1.0.13:** Hỗ trợ GPT-SoVITS v3 và mô hình tinh chỉnh bằng LoRA. Có thể ghi âm tham chiếu trực tiếp từ micrô hoặc âm thanh máy tính và tự động chuyển thành văn bản.

## Phần mềm liên quan

- [VCClient – thay đổi giọng nói theo thời gian thực](https://github.com/w-okada/voice-changer)

## Tải xuống

Tải ứng dụng từ [kho Hugging Face](https://huggingface.co/wok000/ttsclient000/tree/main). Video hướng dẫn: [tiếng Nhật](https://youtu.be/deOsmixKfbw), [tiếng Anh](https://youtu.be/BhSIvoxSuxQ), [tiếng Hàn](https://youtu.be/FZINjbzdUgg), [tiếng Trung](https://youtu.be/IkOMV6rViog), [tiếng Quảng Đông](https://youtu.be/4Ms_9SBIbKk).

- **win_std:** Dành cho Windows, chạy bằng CPU; chậm hơn bản CUDA nhưng hoạt động trên các CPU đời mới có cấu hình phù hợp.
- **win_cuda:** Dành cho Windows với GPU NVIDIA; sử dụng tăng tốc phần cứng GPU.
- **mac:** Dành cho Mac dùng Apple silicon (M1, M2, M3, v.v.).

## Sử dụng

- Giải nén tệp ZIP, chạy `start_http.bat` và mở địa chỉ URL được hiển thị trong trình duyệt.
- Dùng `start_https.bat` để truy cập từ xa.
- Người dùng nâng cao có thể dùng `start_http_with_ngrok.bat` để truy cập qua đường hầm ngrok.
- Để sử dụng tiếng Hàn trên Windows, trước tiên hãy chạy `download_korean_module.bat`.
- Trên bản Mac, thay phần mở rộng `.bat` bằng `.command`.
- Để đổi ngôn ngữ giao diện, chọn `vi` trong mục ngôn ngữ trên thanh tiêu đề.

### GPT-SoVITS

Xem kho chính thức [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) để biết chi tiết về mô hình. Trước khi tạo giọng nói, hãy chọn mô hình, âm thanh tham chiếu và văn bản tương ứng. Trong TTSClient, mỗi nhân vật giọng nói có thể có nhiều âm thanh và văn bản tham chiếu.

![Giao diện TTSClient](https://github.com/user-attachments/assets/032a65ed-b9d5-4f8a-8efe-73bd10b66593)

#### Tạo giọng nói

1. Chọn mô hình và nhân vật giọng nói tham chiếu ((1), (2)).
2. Chọn âm thanh và văn bản tham chiếu đã đăng ký (3).
3. Nhập văn bản cần đọc và tạo giọng nói (4).

#### Đăng ký mô hình và giọng nói tham chiếu

- Đăng ký mô hình bằng nút chỉnh sửa trong khu vực chọn mô hình.
- Đăng ký nhân vật giọng nói bằng nút chỉnh sửa trong khu vực nhân vật.
- Chọn một ô chưa đăng ký trong khu vực chọn âm thanh tham chiếu để thêm âm thanh và văn bản.

## Chạy từ mã nguồn (nâng cao)

### Ubuntu

Yêu cầu: `cmake` và Poetry.

```sh
git clone https://github.com/w-okada/ttsclient.git
cd ttsclient/
git submodule update --init --recursive
sed -i '/pyopenjtalk/d' pyproject.toml
poetry install

wget "https://files.pythonhosted.org/packages/source/p/pyopenjtalk/pyopenjtalk-0.4.0.tar.gz"
tar xzf pyopenjtalk-0.4.0.tar.gz
sed -i -E 's/cmake_minimum_required\(VERSION[^\)]*\)/cmake_minimum_required(VERSION 3.5...3.31)/' pyopenjtalk-0.4.0/lib/open_jtalk/src/CMakeLists.txt
rm pyopenjtalk-0.4.0.tar.gz
tar czf pyopenjtalk-0.4.0.tar.gz pyopenjtalk-0.4.0/
poetry run pip install pyopenjtalk-0.4.0.tar.gz
poetry run main cui
```

Để truy cập từ xa, chạy `poetry run main cui --https true`.

### Sử dụng CUDA

```sh
poetry add onnxruntime-gpu==1.20.1
poetry remove torch
poetry add torch==2.4.1 torchaudio==2.4.1 --source torch_cuda12
```

### Sử dụng DirectML

```sh
poetry add onnxruntime-directml==1.19.2
```

## Lời cảm ơn

- [JVNV Corpus](https://sites.google.com/site/shinnosuketakamichi/research-topics/jvnv_corpus)
