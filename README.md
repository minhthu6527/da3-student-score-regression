# Dự án 3: Dự đoán điểm bằng hồi quy tuyến tính

## Chạy trên máy
Mở terminal trong thư mục này (nên dùng Python 3.12):

```
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate        # macOS / Linux
pip install -r requirements.txt
python -m training.generate_data
python -m training.train_model
voila app.ipynb --no-browser --port=8866
```
Mở http://localhost:8866

## Đưa lên GitHub
Tạo repository trống trên GitHub, rồi:
```
git init
git add .
git commit -m "Nop bai"
git branch -M main
git remote add origin https://github.com/TEN_CUA_BAN/TEN_REPO.git
git push -u origin main
```

## Deploy lên Render
New > Blueprint > chọn repository vừa push > Apply. Render đọc file `render.yaml`
(đã để `plan: free`). Xong sẽ có link dạng https://...onrender.com.
Gói free tự ngủ khi lâu không dùng nên lần mở đầu sẽ chậm.

## Giải thích code (để trả lời khi vấn đáp)
- `generate_data.py`: tạo 500 dòng dữ liệu giả (seed=42).
- `train_model.py`: chia 80/20, Pipeline gồm điền thiếu -> chuẩn hóa -> LinearRegression.
- MAE: sai số tuyệt đối trung bình; RMSE: phạt nặng sai số lớn; R2: càng gần 1 càng tốt.
  Kết quả chạy thử: MAE 0.389, RMSE 0.488, R2 0.905.
- `app.ipynb`: chỉ nạp mô hình đã lưu và dự đoán, không huấn luyện lại.
