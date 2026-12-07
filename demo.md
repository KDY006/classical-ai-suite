# Kịch Bản Quay Video Demo Dự Án Nhập Môn Trí Tuệ Nhân Tạo (503043)

> Hình thức quay: Quay toàn màn hình không cần thuyết minh (**Terminal + Cửa sổ PyGame + VS Code / PDF**), trình bày đầy đủ lần lượt từ **Kiểm chứng tự động -> Task 1 -> Task 2 -> Task 3 -> Notebook -> Báo cáo IEEE**. Tổng thời lượng dự kiến: **6 – 7 phút**.

---

## 0. Chuẩn Bị Trước Khi Bấm Quay

Mở Terminal (**macOS/Linux**) hoặc PowerShell (**Windows**) tại thư mục gốc dự án (`d:\3.1. AI\Final`) và thiết lập biến môi trường để không sinh thư mục cache `__pycache__` khi chạy demo:

```powershell
# Windows (PowerShell)
$env:PYTHONDONTWRITEBYTECODE="1"
$env:PYTHONIOENCODING="utf-8"
```

*(Nếu dùng venv thì kích hoạt `.\.venv\Scripts\Activate.ps1`; nếu dùng trực tiếp Python đã cài trên máy thì thay `python` trong các câu lệnh bên dưới bằng `& "F:\Python311\python.exe"`. Trên macOS/Linux dùng `source .venv/bin/activate`, `export PYTHONDONTWRITEBYTECODE=1` và thay `python` bằng `python3`.)*

---

## 1. Phân Cảnh 1 (0:00 – 0:30): Kiểm Chứng Tự Động Toàn Bộ 3 Nhiệm Vụ

Chạy liên tiếp 3 lệnh `--verify` trong Terminal và dừng 2–3 giây tại mỗi bảng kết quả để chứng minh phần mềm vượt qua toàn bộ bộ ca kiểm thử:

```bash
python source/task1/main_task1.py --verify
python source/task2/main_task2.py --verify
python source/task3/main_task3.py --verify
```

**Kết quả cần hiển thị trên màn hình:**
- Task 1: `KET LUAN: TAT CA 5 NHOM KIEM CHUNG DEU DAT.`
- Task 2: `KET LUAN: TAT CA 6 NHOM KIEM CHUNG DEU DAT.`
- Task 3: `Ket qua tong hop: 22/22 kiem thu dat.`

---

## 2. Phân Cảnh 2 (0:30 – 2:10): Nhiệm Vụ 1 — N-Queen (`Glucose3` & `Min-Conflicts`)

### A. Giao diện dòng lệnh CLI (~35 giây)

1. Minh họa chuyển đổi Logic mệnh đề $P_{r,c}$ sang CNF (gom nhóm `ALO`/`AMO`, khử kéo theo, công thức tổng số mệnh đề và kiểm tra UNSAT cho $N=2,3$):

```bash
python source/task1/main_task1.py --explain-cnf 4
```

2. Chạy thực nghiệm so sánh thuật toán trên Terminal *(dùng bộ tham số gọn để quay video mượt; có thể bỏ các cờ phụ để chạy cấu hình mặc định)*:

```bash
python source/task1/main_task1.py --cli --sat-sizes 4 8 16 30 50 --mc-sizes 8 16 32 64 --trials 10
```

### B. Giao diện PyGame `MinimalNQueenUI` (~65 giây)

```bash
python source/task1/main_task1.py
```

**Thao tác lần lượt trên cửa sổ PyGame:**
1. **Minh họa xung đột & từng bước (`N = 8`):**
   - Bấm **`Ngẫu nhiên`** vài lần để hiển thị các quân hậu đỏ trên nền hồng kèm **tia tấn công nét đứt**.
   - Bấm **`Từng bước`** 2–3 lần (quan sát viền đậm ở cột vừa dời và số cặp xung đột giảm dần), sau đó bấm **`Phát`** để giải tới nghiệm.
2. **Minh họa SAT `Glucose3`:**
   - Chọn **`12`** (hoặc `16`) ở hàng kích thước -> chọn thuật toán **`Glucose3`** -> bấm **`Giải ngay`** để hiển thị nghiệm, bảng phân rã mệnh đề `ALO`/`AMO` và thông số CDCL.
3. **Đối chứng Heuristic đề xuất (`N = 32`):**
   - Chọn **`32`** -> chọn **`Max-Conflict + Tabu thích nghi`** -> bấm **`So sánh`** để hiển thị bảng đối chiếu trực tiếp giữa bản chuẩn và heuristic đề xuất trên cùng bàn cờ khởi tạo.
4. Đóng cửa sổ PyGame để sang Nhiệm vụ 2.

---

## 3. Phân Cảnh 3 (2:10 – 4:10): Nhiệm Vụ 2 — Đấu Tăng (`Zero-Sum Game`, Bot Ngoài & Người Chơi)

### A. Giao diện dòng lệnh CLI (~35 giây)

1. In mô hình 6 thành phần Zero-Sum Game và luật vật lý (`Tank=6 HP`, `Base=9 HP`, `BrickWall=3 HP`, đạn bay `3` ô kiểm tra va chạm từng ô một):

```bash
python source/task2/main_task2.py --explain-model
```

2. Chạy thực nghiệm Tầng 1 (`4` cấu hình trên `7×7`), Tầng 2 (`9×9`, `11×11`) và trận mẫu có bot ngoài:

```bash
python source/task2/main_task2.py --cli --repeats 1
```

### B. Giao diện Đấu trường PyGame `TankBattleArenaUI` (~85 giây)

```bash
python source/task2/main_task2.py --map endgame_duel_7x7
```

**Thao tác lần lượt trên cửa sổ PyGame:**
1. **Tầng 1 (`Tàn cuộc Đối đầu (7x7)`):**
   - Chọn **`MAX: Heuristic Alpha-Beta (sâu 4)`** vs **`MIN: Alpha-Beta thuần (cắt 6)`**.
   - Bấm **`Từng bước`** 3–4 lượt (quan sát đường đạn nét đứt, thanh HP tường gạch `3 -> 2 -> 1`, số nút duyệt và nhánh cắt tỉa bên sidebar) -> bấm **`Tự chạy`** đến khi kết thúc trận.
2. **Tầng 2 & Nạp bot nhóm ngoài (`Giao lộ Hỏa lực (9x9)`):**
   - Bấm **`Bản đồ:`** để chuyển sang **`Giao lộ Hỏa lực (9x9)`** (hoặc **`Công thành Pháo đài (11x11)`**).
   - Bấm **`Nạp lại Bot nhóm ngoài (2 bot)`** để show tính năng quét nóng `external_agents/`.
   - Chọn **`MAX: Heuristic Alpha-Beta (sâu 4)`** đấu với một bot ngoài (`sample_oop_bot` hoặc `sample_dict_bot`), kéo thanh tốc độ sang phải và bấm **`Tự chạy`** xem giao tranh né trụ thép trung tâm.
3. **Chế độ Người chơi vs AI (~10–15 giây):**
   - Bấm **`Đặt lại`** -> đổi **`MAX:`** sang **`Người chơi (Bàn phím)`**.
   - Dùng **`WASD` / Mũi tên** để di chuyển và **`Space`** để bắn thử 1–2 phát đạn -> đóng cửa sổ PyGame.

---

## 4. Phân Cảnh 4 (4:10 – 6:10): Nhiệm Vụ 3 — Câu Đố Kakuro (`CSP`, Visualizer & `BoardEditor`)

### A. Giao diện dòng lệnh CLI (~30 giây)

1. In mô hình CSP $\langle X, D, C \rangle$, bất biến tổng ngang = tổng dọc và độ thu hẹp miền sau tiền xử lý trên 4 bảng:

```bash
python source/task3/main_task3.py --explain-csp
```

2. Chạy benchmark 3 chế độ (`Quay lui cơ bản`, `Kiểm tra tiến + MRV`, `AC-3 mở rộng + MRV/Bậc/LCV`) trên cả 4 bảng:

```bash
python source/task3/main_task3.py --cli --trials 5
```

### B. Giao diện PyGame `KakuroVisualizerUI` & `BoardEditor` (~90 giây)

```bash
python source/task3/main_task3.py
```

**Thao tác lần lượt trên cửa sổ PyGame:**
1. **Chế độ Giải (trực quan hóa quay lui & cắt tỉa miền `3×3`):**
   - Chọn bảng **`5×5`** -> chọn **`Quay lui cơ bản`** -> bấm **`Phát`** khoảng 2–3 giây rồi **`Tạm dừng`** (show các bước `REJECT` / `BACKTRACK` màu đỏ).
   - Chọn **`Kiểm tra tiến + MRV`** -> bấm **`Bước tiếp`** từng nhịp để show lưới ứng viên `1..9` bên trong ô trắng và các chữ số bị gạch chéo đỏ khi lan truyền (`PRUNE`).
   - Chọn bảng **`9×9`** -> chọn **`AC-3 mở rộng + MRV/Bậc/LCV`** -> bấm **`Bước cuối`** (hoặc **`Phát`**) để show bảng giải hoàn chỉnh màu xanh ngọc với **`0` quay lui (`48` nút)**.
2. **Chế độ Soạn thảo (`BoardEditor`):**
   - Bấm nút chuyển sang chế độ **Soạn thảo** ở góc phải thanh tiêu đề -> chọn 1 ô trên lưới, thử đổi loại ô (`Ô trắng` / `Ô đen / gợi ý`), nhập tổng hoặc chữ số cho trước.
   - Mở nhanh **`Sửa nhanh (Bulk)`** hoặc bấm **`Sinh gợi ý mới`** và **`Kiểm tra hợp lệ`** -> bấm **`Giải bảng hiện tại`** để quay về trình giải chạy ra nghiệm.
   - Đóng cửa sổ PyGame.

---

## 5. Phân Cảnh 5 (6:10 – 6:45): Sổ Tay Notebook (`.ipynb`) & Báo Cáo IEEE (`report.pdf`)

1. Mở lần lượt 3 sổ tay trong VS Code (cuộn qua các bảng số liệu và biểu đồ PNG đã lưu sẵn 100% outputs, **không cần chạy lại**):
   - `source/task1/experiments_task1.ipynb`
   - `source/task2/benchmark_task2.ipynb`
   - `source/task3/experiments_task3.ipynb`
2. Mở `report.pdf` (cuộn từ trang 1 đến hết trang 5 chuẩn 2 cột IEEE: đủ 8 hình, 3 bảng, mục Phân công & mức độ hoàn thành, Tự đánh giá và Tài liệu tham khảo) và lướt nhanh qua `README.md` để kết thúc video.

---

## 6. Dọn Dẹp Sau Khi Quay Xong (Trước Khi Nén Bài Nộp)

Xóa các thư mục cache nếu phát sinh trong quá trình quay (lưu ý không đưa `demo.md` hay `report.md` vào file `.zip` nộp bài cuối kỳ):

```powershell
Get-ChildItem -Recurse -Directory -Include __pycache__,.ipynb_checkpoints | Remove-Item -Recurse -Force
```
