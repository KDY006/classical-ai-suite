# Hướng Dẫn Cài Đặt & Chạy Mã Nguồn (`source/`)

Tài liệu hướng dẫn thiết lập môi trường và khởi chạy trực tiếp từng bài toán từ bên trong thư mục `source/`.

---

## 1. Cài Đặt Môi Trường (Windows / macOS / Linux)

Yêu cầu **Python 3.10 – 3.12**. Mở Terminal (macOS / Linux) hoặc PowerShell / CMD (Windows) tại thư mục `source/`:

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirement.txt
```

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r requirement.txt
```
*(Nếu PowerShell chặn thực thi script, có thể chạy bằng Command Prompt: `.\.venv\Scripts\activate.bat`. Sau khi đã kích hoạt môi trường ảo `.venv`, mọi lệnh `python` bên dưới dùng giống nhau trên mọi hệ điều hành.)*

---

## 2. Chạy Nhanh & Khởi Chạy Từng Task (Đứng tại thư mục `source/`)

### Kiểm thử nhanh toàn bộ 3 Task (khuyến nghị chạy trước để xác nhận môi trường)
```bash
python task1/main_task1.py --verify
python task2/main_task2.py --verify
python task3/main_task3.py --verify
```

### Task 1: Bài toán N-Queen (`Glucose3` SAT & `Min-Conflicts`)
```bash
# Mở giao diện PyGame (chạy ngay, từng bước, phát tự động, so sánh nhanh)
python task1/main_task1.py

# In minh họa chuyển đổi Logic mệnh đề sang CNF cho bàn cờ N=4 (tiếng Việt không dấu)
python task1/main_task1.py --explain-cnf 4

# Chạy thực nghiệm đầy đủ trên dòng lệnh (tiếng Việt không dấu tránh lỗi font)
python task1/main_task1.py --cli

# Chạy bộ kiểm thử tự động toán học và hiệu năng (5/5)
python task1/main_task1.py --verify
```
- Notebook thực nghiệm (đã lưu đủ output ở tất cả các cell): `task1/experiments_task1.ipynb`.

### Task 2: Trò chơi Tank Battle (Tìm kiếm đối kháng & Giao diện PyGame)
```bash
# Mở giao diện đồ họa PyGame (1160x720, AI vs AI, Người vs AI, nạp bot nhóm ngoài)
python task2/main_task2.py

# In tóm tắt mô hình Zero-Sum Game 6 thành phần và vật lý đạn bay (tiếng Việt không dấu)
python task2/main_task2.py --explain-model

# Chạy thực nghiệm đối sánh 4 cấu hình thuật toán trên dòng lệnh (tiếng Việt không dấu)
python task2/main_task2.py --cli

# Chạy bộ kiểm thử tự động 6 nhóm (vật lý, bất biến, 4 thuật toán, bot ngoài)
python task2/main_task2.py --verify
```
- Các điều khiển trên giao diện: chọn bản đồ, chọn bộ điều khiển `MAX` / `MIN`, `Nạp lại Bot nhóm ngoài`, `Tự chạy`/`Tạm dừng`, `Từng bước`, `Đặt lại` và thanh trượt tốc độ.
- Notebook thực nghiệm (đã lưu đủ output tiếng Việt ở tất cả các cell): `task2/benchmark_task2.ipynb`.

### Task 3: Câu đố Kakuro (Bộ giải CSP & Giao diện PyGame)
```bash
# Mở giao diện đồ họa PyGame (1160x720, trực quan CSP & trình soạn thảo)
python task3/main_task3.py

# In mô hình hóa <X, D, C>, bất biến tổng và hiệu quả tiền xử lý 2 tầng (tiếng Việt không dấu)
python task3/main_task3.py --explain-csp

# Chạy benchmark đối sánh 3 chế độ trên 4 bảng mẫu (tiếng Việt không dấu)
python task3/main_task3.py --cli --trials 10

# Chạy bộ kiểm thử tự động (CSP, 3 chế độ, BoardEditor và các trường hợp biên)
python task3/main_task3.py --verify
```
- Các điều khiển trên giao diện: chọn nhanh bảng mẫu (`5×5`, `6×6`, `8×8`, `9×9`), chọn 3 chế độ giải (`Quay lui cơ bản`, `Kiểm tra tiến + MRV`, `AC-3 mở rộng + MRV/Bậc/LCV`), `Phát`/`Tạm dừng`, `Bước tiếp`/`Trước`, `Đặt lại`, `Bước cuối`, thanh tốc độ, và `Sửa bảng` / `Dừng & Sửa bảng` mở trình soạn thảo bảng tùy chỉnh (`BoardEditor` & `Bulk Edit`).
- Notebook thực nghiệm (đã lưu đủ output tiếng Việt ở tất cả các cell): `task3/experiments_task3.ipynb`.

---

## 3. Hướng Dẫn Tích Hợp Bot Nhóm Khác Vào Task 2 (`external_agents/`)

Đặt file `.py` chứa thuật toán của nhóm khác vào `task2/agents/external_agents/`, sau đó nhấn nút **`Nạp lại Bot nhóm ngoài`** trên giao diện PyGame của Task 2:
1. **Chuẩn OOP**: Kế thừa `task2.agents.base_agent.BaseTankAgent` và cài đặt `choose_action(self, state) -> str` (xem mẫu `sample_oop_bot.py`).
2. **Chuẩn Dictionary Adapter**: Khai báo `BOT_NAME` và hàm `def get_action(obs: dict) -> str` trả về 1 trong 6 hành động hợp lệ `"MOVE_UP"`, `"MOVE_DOWN"`, `"MOVE_LEFT"`, `"MOVE_RIGHT"`, `"FIRE"`, `"STAY"` (xem mẫu `sample_dict_bot.py`).
