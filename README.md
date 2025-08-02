# DUCK-Net

DUCK-Net là một dự án mã nguồn mở về mạng nơ-ron sâu (Deep Learning) dành cho các bài toán xử lý ảnh y tế.

## Tính năng

- Kiến trúc mạng DUCK-Net cho phân đoạn ảnh y tế
- Hỗ trợ huấn luyện và kiểm thử trên các bộ dữ liệu phổ biến
- Tùy chỉnh các tham số huấn luyện dễ dàng
- Đánh giá hiệu năng với các chỉ số chuẩn

## Yêu cầu hệ thống

- Python >= 3.8
- PyTorch >= 1.10
- Các thư viện: numpy, opencv-python, tqdm, matplotlib

## Cài đặt

```bash
git clone https://github.com/yourusername/DUCK-Net.git
cd DUCK-Net
pip install -r requirements.txt
```

## Sử dụng

### Huấn luyện mô hình

```bash
python train.py --config configs/config.yaml
```

### Kiểm thử mô hình

```bash
python test.py --weights path/to/model.pth
```

## Cấu trúc thư mục

- `models/`: Chứa các kiến trúc mạng
- `datasets/`: Xử lý dữ liệu đầu vào
- `train.py`: Script huấn luyện
- `test.py`: Script kiểm thử
- `configs/`: Lưu các file cấu hình



## Thư mục

Tác giả: [Phúc Lê]
Email: [phucle9426@gmail.com]