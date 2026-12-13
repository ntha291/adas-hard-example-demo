# ADAS Data Engine — GitHub Pages Demo (`K5_L23_G053_V1`)

Phiên bản web tĩnh 100% (chạy 24/7 trên **GitHub Pages**, không cần server backend, tắt máy vẫn truy cập được với 1 link cố định duy nhất):
- **15 ca khó tiêu biểu từ `D_test`:** hiển thị tức thì `0 ms` từ `data/samples_cache.json` với đủ cả **4 model** (`R0 Baseline`, `Nhánh 1 scen1_E3_mix70`, `Nhánh 2 scen2_E3_mix70`, `Nhánh 3 R3_mix70_4k`).
- **Tải ảnh mới bất kỳ:** suy luận trực tiếp trên trình duyệt người xem bằng **ONNX Runtime Web (WebGPU / WebAssembly)** cho cả **4 model** (`models/*.onnx`, mỗi file ~77.9 MB FP32, `imgsz=640`, tự lưu Cache trình duyệt sau lần tải đầu).

## Đưa lên GitHub Pages (5 bước)

1. Tạo một repository **Public** mới trên GitHub (ví dụ `adas-hard-example-demo`), **không** thêm README/gitignore sẵn.
2. Mở PowerShell trong thư mục `github_pages_demo/` và đẩy lên nhánh `main` (**lưu ý: KHÔNG dùng `git lfs`** vì GitHub Pages không phục vụ file LFS; mỗi file `.onnx` đều dưới 78 MB nên đẩy thẳng bằng Git thường):

```powershell
cd c:\Users\DELL\Documents\Build_phase\github_pages_demo
git init -b main
git add .
git commit -m "Deploy static ADAS Data Engine + ONNX Web demo to GitHub Pages"
git remote add origin https://github.com/<USER_CUA_BAN>/<TEN_REPO>.git
git push -u origin main
```

3. Trên GitHub, vào **Settings → Pages**:
   - **Source:** chọn **Deploy from a branch**
   - **Branch:** chọn **`main`** và thư mục **`/ (root)`** → bấm **Save**.
4. Chờ 1–2 phút để GitHub Actions deploy xong.
5. Link cố định vĩnh viễn của bạn sẽ là:
   `https://<USER_CUA_BAN>.github.io/<TEN_REPO>/`
