# CIFAR-10 Custom CNN

Thiết kế và huấn luyện 3 mạng CNN trên CIFAR-10 với input 32×32×3. Train trên Google Colab.

## Yêu cầu

| Model | Conv | MaxPool | torch.cat | Cộng tensor | FC | Parameters |
|---|---|---|---|---|---|---|
| 1 | ≥10 conv3x3 | 2 | 2 | 2 | 3 | 5M – 10M |
| 2 | ≥10 conv5x5 | 2 | 3 | 3 | đúng 1 | 10M – 15M |
| 3 | ≥10 conv3x3 + ≥10 conv5x5 | 3 | 4 | 4 | đúng 2 | 15M – 20M |

Huấn luyện từ 10 đến 50 vòng lặp, tham số mặc định từ `cifar10_tutorial.ipynb`.

## Cấu trúc

```
notebooks/   model1-3.ipynb - mỗi notebook chạy độc lập trên Colab
diagrams/    sơ đồ kiến trúc từng model
results/     modelX.csv - kết quả phân lớp tổng thể và cho từng loại
```

## Cách chạy

1. Mở notebook trên Colab, chọn Runtime → GPU.
2. Run all. Kết quả và weight được lưu vào `MyDrive/cifar10-custom-cnn/`.
3. Tải CSV về bỏ vào `results/`, tải notebook (đã có output) về `notebooks/`.

## Kết quả

- Kết quả tham chiếu ở `results/`
