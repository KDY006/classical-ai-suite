# BÁO CÁO ĐỒ ÁN CUỐI KỲ (NHIỆM VỤ 4) - MẪU HỘI NGHỊ IEEE 2 CỘT & MÃ NGUỒN IMPORT OVERLEAF

> **Học phần:** 503043 - Nhập môn Trí tuệ Nhân tạo (Introduction to Artificial Intelligence), Khoa Công nghệ Thông tin, Trường Đại học Tôn Đức Thắng.  
> **Tiêu chuẩn biên dịch Overleaf:** `IEEEtran` `[conference]` 2 cột, tiếng Việt `utf8 + T5 + babel-vietnamese + tgtermes` chạy trên trình biên dịch mặc định **pdfLaTeX**, tích hợp đầy đủ **8 hình minh họa** (biểu đồ thực nghiệm + 3 ảnh chụp giao diện PyGame) và **3 bảng số liệu**, độ dài gói gọn trong giới hạn **tối đa 5 trang**.

---

## Phần 1. Hướng Dẫn Import Vào Overleaf Để Biên Dịch `report.pdf`

### Cách 1: Tải trực tiếp thư mục `report/` (Khuyến nghị)
1. Nén toàn bộ nội dung bên trong thư mục `report/` (`main.tex`, `references.bib` và thư mục `figures/` gồm **8 ảnh PNG**) thành 1 tệp `.zip` (ví dụ `overleaf_report.zip`).
2. Mở [Overleaf](https://www.overleaf.com/), chọn **New Project -> Upload Project** và tải tệp `.zip` lên.
3. Mở **Menu** (góc trên bên trái) và kiểm tra:
   - **Compiler:** `pdfLaTeX` *(mặc định của Overleaf, tương thích gói `tgtermes` + `[T5]{fontenc}` để hiển thị đủ dấu nặng ở tiêu đề chữ in hoa và chữ hoa nhỏ `NHIỆM VỤ 3`, `KẾT LUẬN`, `TÀI LIỆU THAM KHẢO`)*.
   - **Main document:** `main.tex`.
4. Nhấn **Recompile**, xác nhận tổng số trang **<= 5 trang**, tải tệp PDF về và lưu đè thành `report.pdf` ở thư mục gốc dự án.

### Cách 2: Copy-Paste trực tiếp từ tệp `report.md` này
1. Tạo dự án trống (**New Project -> Blank Project**) trên Overleaf.
2. Dán nguyên văn **Phần 3 (`main.tex`)** vào `main.tex` và **Phần 4 (`references.bib`)** vào tệp `references.bib` cùng cấp.
3. Tạo thư mục `figures/` trên Overleaf và tải lên đủ **8 ảnh PNG** từ `report/figures/`:
   - **Task 1:** `task1_glucose3_scaling.png`, `task1_min_conflicts_comparison.png`, `task1_nqueen_ui.png`
   - **Task 2:** `task2_four_algo_comparison.png`, `task2_tier2_9x9_vs_11x11.png`, `task2_arena_ui.png`
   - **Task 3:** `task3_csp_benchmark.png`, `task3_kakuro_ui.png`
4. Chọn Compiler **pdfLaTeX** và nhấn **Recompile**.

---

## Phần 2. Bản Đọc Toàn Văn Báo Cáo (Tiếng Việt)

### Tiêu đề (Title)
**Giải Quyết Các Bài Toán Trí Tuệ Nhân Tạo Cổ Điển Bằng Logic Mệnh Đề, Tìm Kiếm Đối Kháng Và Thỏa Mãn Ràng Buộc**

### Tác giả (Authors - Giảng viên hướng dẫn ở vị trí tác giả cuối cùng)
- **Nguyễn Văn Duy** (`52400010`) - `52400010@student.tdtu.edu.vn`
- **Lê Văn Quý** (`52400153`) - `52400153@student.tdtu.edu.vn`
- **Huỳnh Thiên Đức** (`52400110`) - `52400110@student.tdtu.edu.vn`
- **Lê Tiến Đạt** (`52400105`) - `52400105@student.tdtu.edu.vn`
- **TS. Trịnh Hùng Cường** *(Giảng viên hướng dẫn - tác giả cuối cùng)* - `trinhhungcuong@tdtu.edu.vn`
- *Đơn vị:* Khoa Công nghệ Thông tin, Trường Đại học Tôn Đức Thắng, TP. Hồ Chí Minh, Việt Nam.

### Tóm tắt (Abstract)
Báo cáo trình bày mô hình hóa hình thức, thiết kế hướng đối tượng (OOP) tách rời tầng thuật toán và tầng hiển thị (Model-View), hệ thống ba giao diện PyGame đồng nhất (`1160 × 720`, bảng màu `3` tông dịu mắt) và đánh giá thực nghiệm cho ba bài toán nền tảng học phần **503043** (Nhập môn Trí tuệ Nhân tạo), vận hành ổn định trên môi trường chấm bài **macOS 13.7.8 (Intel Core i5)**:
- **Nhiệm vụ 1 (*N-Queen*):** Mô hình Logic mệnh đề dạng chuẩn hội (CNF) giải bằng `Glucose3` trên $N \in [4, 80]$ (`840.720` mệnh đề tại $N=80$), kết hợp đề xuất heuristic *Max-Conflict + Tabu thích nghi* đạt tỷ lệ thành công `100%` trên $N \in [8, 200]$ (giảm tới `74,6%` bước sửa) cùng giao diện trực quan từng bước `MinimalNQueenUI`.
- **Nhiệm vụ 2 (*Đấu Tăng*):** Trò chơi Tổng bằng không trên `GameState` bất biến với cơ chế đạn bay `3` ô từng bước được đối sánh qua thực nghiệm hai tầng gồm 4 cấu hình (giảm tới `890` lần trạng thái ở Tầng 1 và `89,5%` trên đấu trường `9×9`), đi kèm đấu trường vector `TankBattleArenaUI` hỗ trợ nạp nóng bot nhóm ngoài.
- **Nhiệm vụ 3 (*Kakuro CSP*):** Sự kết hợp tiền xử lý tổ hợp tổng, `AC-3` mở rộng (GAC) và bộ ba heuristic `MRV/Bậc/LCV` giải đúng toàn bộ bốn bảng (`5×5` đến `9×9`, tối đa `48` biến) với `0` lần quay lui cùng giao diện đa luồng `KakuroVisualizerUI` tích hợp `BoardEditor`.

### Tổng hợp số liệu thực nghiệm chính (khớp 100% 3 Notebook đã chạy)
- **Task 1 (`Glucose3`):** $N=50$ (`203.450` mệnh đề, giải `105,00 ms`, tổng `225,21 ms`), $N=80$ (`840.720` mệnh đề, giải `422,69 ms`, tổng `902,29 ms`).
- **Task 1 (`Min-Conflicts`, 50 bàn cờ/mức):** Tabu đề xuất đạt `100%` trên mọi $N \in [8, 200]$: `23,98` bước (`N=8`, giảm `74,6%`), `48,26` bước (`N=16`, giảm `58,7%`), `70,28` bước (`N=64`, giảm `31,1%`), `158,78` bước (`N=200`, giảm `21,7%`).
- **Task 2 (2 tầng):** Tầng 1 Đối đầu: `Minimax` (`30.278` trạng thái, `984,23 ms`), `Alpha-Beta` (`2.213`, `79,22 ms`), `Heuristic Minimax d=4` (`1.004`, `74,69 ms`), `Heuristic Alpha-Beta d=4` (`34` trạng thái, `17/2`, `2,86 ms`). Tầng 2 (`d=4`): `9×9` (`94` vs `895` trạng thái; `8,26 ms` vs `81,83 ms`), `11×11` (`328` vs `1.478`; `38,99 ms` vs `161,06 ms`). Giải đấu `Giao lộ Hỏa lực (9×9)`: toàn thắng 3/3.
- **Task 3 (30 lần/bảng):** Tiền xử lý 2 tầng rút gọn `88,9%` miền trên `5×5` (`12/12` đơn trị) và `9×9` (`48/48` đơn trị). Trên `5×5`: `9.933/1.097/52,72 ms` -> `13/1/0,61 ms` -> `12/0/3,08 ms`. Trên `9×9`: `9.141/988/118,83 ms` -> `100/52/6,61 ms` -> `48/0/47,43 ms`.

---

## Phần 3. Mã Nguồn LaTeX Hoàn Chỉnh `main.tex` (Import Trực Tiếp Vào Overleaf)

```latex
\documentclass[conference]{IEEEtran}
\usepackage[utf8]{inputenc}
\usepackage[T5]{fontenc}
\usepackage[vietnamese]{babel}
\usepackage{tgtermes}
\usepackage{amsmath,amssymb}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage[hidelinks,unicode]{hyperref}

\addto\captionsvietnamese{%
  \renewcommand{\refname}{Tài liệu tham khảo}%
  \renewcommand{\figurename}{Hình}%
  \renewcommand{\tablename}{Bảng}%
}
\renewcommand{\IEEEkeywordsname}{Từ khóa}

\setlength{\fboxsep}{0pt}
\setlength{\fboxrule}{0.4pt}
\setlength{\textfloatsep}{6pt plus 1.5pt minus 2pt}
\setlength{\floatsep}{5pt plus 1pt minus 2pt}
\setlength{\abovecaptionskip}{3pt}

\title{Giải Quyết Các Bài Toán Trí Tuệ Nhân Tạo Cổ Điển Bằng Logic Mệnh Đề, Tìm Kiếm Đối Kháng Và Thỏa Mãn Ràng Buộc}

\author{
\IEEEauthorblockN{Nguyễn Văn Duy (52400010), Lê Văn Quý (52400153),\\
Huỳnh Thiên Đức (52400110), Lê Tiến Đạt (52400105), và TS. Trịnh Hùng Cường}
\IEEEauthorblockA{Khoa Công nghệ Thông tin, Trường Đại học Tôn Đức Thắng, TP. Hồ Chí Minh, Việt Nam\\
Email: \{52400010, 52400153, 52400110, 52400105\}@student.tdtu.edu.vn, trinhhungcuong@tdtu.edu.vn}
}

\begin{document}
\maketitle

\begin{abstract}
Báo cáo trình bày mô hình hóa hình thức, thiết kế hướng đối tượng (OOP) tách rời tầng thuật toán và tầng hiển thị (Model-View), hệ thống ba giao diện PyGame đồng nhất ($1160 \times 720$, bảng màu $3$ tông dịu mắt) và đánh giá thực nghiệm cho ba bài toán nền tảng học phần 503043 (Nhập môn Trí tuệ Nhân tạo), vận hành ổn định trên môi trường chấm bài macOS 13.7.8 (Intel Core i5). Ở Nhiệm vụ~1 ($N$-Queen), mô hình Logic mệnh đề dạng chuẩn hội (CNF) được giải bằng \texttt{Glucose3} trên $N \in [4, 80]$, kết hợp đề xuất heuristic \emph{Max-Conflict + Tabu thích nghi} đạt tỷ lệ thành công $100\%$ trên $N \in [8, 200]$ (giảm tới $74,6\%$ bước sửa) cùng giao diện trực quan từng bước \texttt{MinimalNQueenUI}. Ở Nhiệm vụ~2 (Đấu Tăng), trò chơi Tổng bằng không trên \texttt{GameState} bất biến với cơ chế đạn bay $3$~ô từng bước được đối sánh qua thực nghiệm hai tầng gồm $4$ cấu hình (giảm tới $890$ lần trạng thái ở Tầng~1 và $89,5\%$ trên đấu trường $9\times 9$), đi kèm đấu trường vector \texttt{TankBattleArenaUI} hỗ trợ nạp nóng bot nhóm ngoài. Ở Nhiệm vụ~3 (Kakuro CSP), sự kết hợp tiền xử lý tổ hợp tổng, AC-3 mở rộng (GAC) và bộ ba heuristic MRV/Bậc/LCV giải đúng toàn bộ bốn bảng ($5\times 5$ đến $9\times 9$, tối đa $48$ biến) với $0$ lần quay lui cùng giao diện đa luồng \texttt{KakuroVisualizerUI} tích hợp trình soạn thảo \texttt{BoardEditor}. Toàn bộ hệ thống đạt độ chính xác tuyệt đối trên tập kiểm thử độc lập của cả ba nhiệm vụ.
\end{abstract}

\begin{IEEEkeywords}
Logic mệnh đề, PySAT Glucose3, Min-Conflicts, Tabu thích nghi, Tìm kiếm đối kháng, Alpha-Beta, Kakuro CSP, AC-3 mở rộng, PyGame.
\end{IEEEkeywords}

\section{Nhiệm Vụ 1: Bài Toán N Quân Hậu Với Logic Mệnh Đề Và Tìm Kiếm Cục Bộ}

\subsection{Kiến Trúc OOP, Mô Hình Logic Mệnh Đề Và Chuyển Đổi CNF}
Thư mục \texttt{source/task1/} áp dụng kiến trúc OOP với lớp trừu tượng \texttt{BaseNQueenSolver(ABC)} định nghĩa hợp đồng chung (\texttt{name}, \texttt{solve(n)}) cho hai bộ giải \texttt{Glucose3NQueenSolver} và \texttt{MinConflictsSolver}; giao diện \texttt{MinimalNQueenUI} tách biệt hoàn toàn khỏi lõi thuật toán ($0$ lệnh \texttt{import pygame} trong $6$ module lõi).

Trên bàn cờ $N \times N$, lớp \texttt{PropositionalVariableMapper} gán cho mỗi ô $(r, c) \in \{0, \dots, N-1\}^2$ một biến mệnh đề $P_{r,c}$ ánh xạ song ánh sang chỉ số DIMACS $\text{id}(r, c) = rN + c + 1 \in \{1, \dots, N^2\}$ \cite{russell2020aima}. Phương thức \texttt{NQueenCNFEncoder.discover\_constraint\_groups()} duyệt bàn cờ trong $\mathcal{O}(N^2)$ để gom các ô vào bốn họ tuyến tính (hàng $r$, cột $c$, chéo chính $r-c$, chéo phụ $r+c$) và phát sinh hai nhóm tiên đề:
\begin{enumerate}
    \item \emph{Tồn tại (At-Least-One, viết tắt ALO)}: Mỗi hàng $r$ và mỗi cột $c$ phải có ít nhất một quân hậu, biểu diễn trực tiếp thành mệnh đề tuyển $(P_{r,0} \vee P_{r,1} \vee \dots \vee P_{r,N-1})$ và $(P_{0,c} \vee P_{1,c} \vee \dots \vee P_{N-1,c})$ ở sẵn dạng chuẩn CNF nhằm tăng lực lan truyền đơn vị.
    \item \emph{Không tấn công theo cặp (At-Most-One, viết tắt AMO)}: Mọi cặp ô phân biệt $(r_1, c_1) \prec (r_2, c_2)$ cùng hàng, cột hoặc đường chéo tạo phép kéo theo $P_{r_1,c_1} \Rightarrow \neg P_{r_2,c_2}$, khử trực tiếp bằng luật $(\alpha \Rightarrow \beta) \equiv (\neg\alpha \vee \beta)$ thành mệnh đề nhị nguyên chuẩn CNF $(\neg P_{r_1,c_1} \vee \neg P_{r_2,c_2})$ mà không phát sinh biến phụ Tseitin.
\end{enumerate}

Tổng số mệnh đề CNF (khi bật ALO cột) thỏa công thức đóng bậc ba $\mathcal{O}(N^3)$ tại~\eqref{eq:cnf}, đã kiểm chứng khớp hoàn toàn từ $N=1$ đến $N=25$ và nhận diện đúng trạng thái vô nghiệm (\texttt{UNSAT}) tại $N \in \{2, 3\}$:
\begin{equation}
|C_{\text{CNF}}(N)| = 2N + N^2(N-1) + \frac{N(N-1)(2N-1)}{3}.
\label{eq:cnf}
\end{equation}

\subsection{Thực Nghiệm Glucose3 Và Heuristic Max-Conflict + Tabu Thích Nghi}
Sử dụng \texttt{Glucose3} của \texttt{PySAT} \cite{audemard2009glucose,ignatiev2018pysat}, thực nghiệm đo trung vị $3$ lần chạy sau warm-up trên $15$ mốc $N \in [4, 80]$ (Hình~\ref{fig:task1_sat}) cho thấy số mệnh đề tăng đúng theo~\eqref{eq:cnf} từ $84$ ($N=4$) lên $203.450$ ($N=50$, giải $105,00$~ms, tổng $225,21$~ms) và $840.720$ ($N=80$, giải $422,69$~ms, tổng $902,29$~ms). Cơ chế học mệnh đề CDCL giữ tốc độ giải ổn định, song chi phí tạo và nạp $\mathcal{O}(N^3)$ mệnh đề chiếm hơn một nửa tổng thời gian khi $N \ge 60$.

\begin{figure}[t]
    \centering
    \includegraphics[width=0.94\columnwidth]{figures/task1_glucose3_scaling.png}
    \caption{Tăng trưởng số mệnh đề CNF và phân rã thời gian mã hóa/giải của \texttt{Glucose3} trên dải $N \in [4, 80]$.}
    \label{fig:task1_sat}
\end{figure}

Trong tìm kiếm cục bộ \texttt{Min-Conflicts} \cite{minton1992minconflicts}, lớp \texttt{NQueenBoard} biểu diễn trạng thái đầy đủ bằng mảng $\text{queens}[c] = r$ kèm ba mảng đếm tần suất hàng và hai đường chéo, cho phép truy vấn và cập nhật xung đột gia tăng trong $\mathcal{O}(1)$. Để tránh kẹt lặp chu trình của chiến lược chọn cột xung đột cực đại thuần túy (\texttt{PureMaxConflictSelector}), nhóm đề xuất lớp \texttt{AdaptiveTabuMaxConflictSelector} kế thừa \texttt{VariableSelectionStrategy} dựa trên tìm kiếm Tabu \cite{glover1989tabu} gồm bốn cơ chế: (i)~chọn cột chưa bị cấm nhiều xung đột nhất, phá hòa theo tuổi lâu chưa di chuyển; (ii)~thời hạn cấm thích nghi $T_{\text{eff}}(k) = \min(\max(2, \min(6, \text{round}(0,10N))), \lfloor k/2 \rfloor)$ theo số cột xung đột $k$ (tự tắt khi $k \le 2$); (iii)~ân xá $\mathcal{O}(1)$ khi nước đi triệt tiêu toàn bộ xung đột ngay; và (iv)~thoát cực trị cục bộ chặt bằng cách dịch chuyển một cột chưa xung đột khi khóa ở $1$ cặp xung đột hoặc đình trệ liên tiếp.

\begin{figure}[t]
    \centering
    \includegraphics[width=0.94\columnwidth]{figures/task1_min_conflicts_comparison.png}
    \caption{Đối sánh $3$ chiến lược \texttt{Min-Conflicts} trên $50$ bàn cờ chung/mức $N \in [8, 200]$ và đường cong hội tụ tại $N=64$.}
    \label{fig:task1_mc}
\end{figure}

\begin{table}[t]
\centering
\caption{Tổng Hợp Thực Nghiệm N-Queen (CNF \& 50 Bàn Cờ Min-Conflicts)}
\label{tab:nqueen}
\resizebox{\columnwidth}{!}{%
\begin{tabular}{cccccc}
\toprule
\textbf{$N$} & \textbf{Mệnh đề CNF} & \textbf{Chuẩn (bước)} & \textbf{Max thuần} & \textbf{Tabu đề xuất} & \textbf{Giảm bước} \\
\midrule
8 & 744 & 94,42 (98\%) & 146,40 (96\%) & \textbf{23,98 (100\%)} & \textbf{+74,6\%} \\
16 & 6.352 & 116,92 (98\%) & 253,66 (92\%) & \textbf{48,26 (100\%)} & \textbf{+58,7\%} \\
32 & 52.320 & 81,60 (100\%) & 68,60 (100\%) & \textbf{70,10 (100\%)} & +14,1\% \\
64 & 430.208 & 101,94 (100\%) & 92,48 (100\%) & \textbf{70,28 (100\%)} & \textbf{+31,1\%} \\
100 & 1.646.900 & 136,96 (100\%) & 120,46 (100\%) & \textbf{109,28 (100\%)} & +20,2\% \\
150 & 5.572.800 & 172,44 (100\%) & 151,62 (100\%) & \textbf{134,86 (100\%)} & +21,8\% \\
200 & 13.253.600 & 202,76 (100\%) & 176,20 (100\%) & \textbf{158,78 (100\%)} & \textbf{+21,7\%} \\
\bottomrule
\end{tabular}%
}
\end{table}

Trên $50$ bàn cờ khởi tạo dùng chung cho mỗi mức $N \in [8, 200]$ (giới hạn $2.500$ bước, Bảng~\ref{tab:nqueen}, Hình~\ref{fig:task1_mc}), heuristic đề xuất là chiến lược duy nhất đạt tỷ lệ thành công $100\%$ ở mọi kích thước, giảm $74,6\%$ bước tại $N=8$ ($0,23$~ms so với $0,58$~ms), $58,7\%$ tại $N=16$ ($0,50$~ms so với $0,99$~ms) và $21,7\%$ tại $N=200$ ($12,74$~ms so với $12,96$~ms).

\subsection{Giao Diện PyGame Trực Quan Hóa N-Queen}
Nhằm hỗ trợ quan sát trực tiếp quá trình tìm kiếm và kiểm thử trực quan, nhóm phát triển lớp \texttt{MinimalNQueenUI} trong \texttt{ui\_nqueen.py} (Hình~\ref{fig:task1_ui}) theo bộ quy chuẩn giao diện thống nhất ($1160 \times 720$, sử dụng ba tông màu tương phản rõ ràng: trung tính giấy/mực, xanh ngọc trầm và đỏ gạch trầm):
\begin{itemize}
    \item \emph{Trực quan bàn cờ và xung đột}: Vẽ biểu tượng quân hậu dạng vector tự co giãn theo kích thước lưới; phân biệt trực tiếp hậu hợp lệ (xanh ngọc khi $0$ xung đột), hậu an toàn (mực đen) và hậu đang xung đột (đỏ gạch trên nền đỏ nhạt kèm \emph{tia tấn công nét đứt} từ \texttt{NQueenBoard.attacking\_pairs()} khi $N \le 20$); đóng khung viền đậm $2$~px tại cột vừa dịch chuyển.
    \item \emph{Tương tác và tách rời Model-View}: Cho phép chọn nhanh $N \in \{4, 8, 12, 16, 20, 32, 50\}$ hoặc tùy chỉnh $N \in [4, 100]$, chuyển $4$ thuật toán (\texttt{Glucose3}, chuẩn, đối chứng, Tabu đề xuất), điều khiển \texttt{Giải ngay}, \texttt{Ngẫu nhiên}, \texttt{Từng bước}, \texttt{Phát/Tạm dừng} (đọc từng \texttt{StepSnapshot} qua generator \texttt{iter\_solve()}), chỉnh tốc độ từ $1$ đến $60$~bước/giây và nút \texttt{So sánh} chạy đối chứng bản chuẩn với bản đề xuất trên cùng bàn cờ khởi tạo; khi dùng \texttt{Glucose3}, bảng thông số hiển thị phân rã mệnh đề \texttt{ALO}/\texttt{AMO} cùng số quyết định, xung đột và lan truyền CDCL.
\end{itemize}

\begin{figure}[t]
    \centering
    \fbox{\includegraphics[width=0.89\columnwidth]{figures/task1_nqueen_ui.png}}
    \caption{Giao diện PyGame \texttt{MinimalNQueenUI} ($1160 \times 720$) trực quan hóa từng bước sửa xung đột với tia tấn công nét đứt và bảng thông số.}
    \label{fig:task1_ui}
\end{figure}

\section{Nhiệm Vụ 2: Trò Chơi Đấu Tăng Đối Kháng Với Tìm Kiếm Tổng Bằng Không}

\subsection{Mô Hình Zero-Sum Game, Kiến Trúc Bất Biến Và Hàm Lượng Giá}
Thư mục \texttt{source/task2/} tổ chức thành $3$ tầng OOP: \texttt{engine/} (mô hình và vật lý), \texttt{agents/} ($4$ bộ tìm kiếm đối kháng kế thừa \texttt{BaseTankAgent} cùng \texttt{external\_agents/}) và \texttt{ui/} (\texttt{TankBattleArenaUI}). Trò chơi Đấu Tăng được mô hình hóa thành $\mathcal{G} = \langle S_0, \text{PLAYER}, \text{ACTIONS}, \text{RESULT}, \text{TERMINAL}, \text{UTILITY} \rangle$ \cite{russell2020aima,knuth1975alphabeta} trên lớp \texttt{GameState} bất biến (\texttt{@dataclass(frozen=True)}, \texttt{MappingProxyType}, \texttt{frozenset}) gồm các thực thể \texttt{Tank} ($\text{HP}=6$), \texttt{Base} ($\text{HP}=9$), \texttt{BrickWall} ($\text{HP}=3$), \texttt{SteelWall} và \texttt{Bullet} (sát thương $1$). Phương thức \texttt{TankBattleEngine.apply\_action()} xử lý tập $6$ hành động $\{\texttt{MOVE\_UP}, \texttt{MOVE\_DOWN}, \texttt{MOVE\_LEFT}, \texttt{MOVE\_RIGHT}, \texttt{FIRE}, \texttt{STAY}\}$: di chuyển luôn xoay hướng nòng và tiến $1$~ô nếu trống; đạn tồn tại xuyên lượt, bay tối đa $3$~ô mỗi chu kỳ và kiểm tra va chạm tuần tự từng ô một, dừng ngay tại vật cản đầu tiên. Trạng thái kết thúc trả về tiện ích tổng bằng không $\pm 1000$ hoặc $0$ nếu hòa.

Tại nút cắt độ sâu $d$, hàm lượng giá phản đối xứng \texttt{TacticalEvaluator.evaluate()} theo~\eqref{eq:eval} ($\text{EVAL}(s, \text{MAX}) + \text{EVAL}(s, \text{MIN}) = 0$) sử dụng khoảng cách BFS né tường thép có cache $\mathcal{O}(1)$ (\texttt{steel\_aware\_distance()}) và điểm lá chắn tường gạch quanh căn cứ:
\begin{align}
\text{EVAL}(s, p) &= 130\,\Delta\text{HP}_{\text{tank}} + 165\,\Delta\text{HP}_{\text{base}} + 7,5\,\Delta\text{HP}_{\text{shield}} \nonumber\\
&\quad + 6\,\Delta d_{\text{BFS}} + \Delta\text{Offense}(s) + 70\,\Delta\text{Threat}(s).
\label{eq:eval}
\end{align}
\texttt{HeuristicAlphaBetaAgent} tích hợp~\eqref{eq:eval} cùng \texttt{order\_actions()} (ưu tiên nước đi tốt nhất từ bảng băm, bắn trúng mục tiêu, né đạn) và bảng băm \texttt{TTEntry} kiểm tra độ sâu an toàn, bảo toàn chính xác giá trị của \texttt{HeuristicMinimaxAgent}.

\subsection{Thực Nghiệm Hai Tầng, Giải Đấu Và Đấu Trường PyGame Vector}
Vì ván đầy máu cần tối thiểu $12$ nửa lượt (ply) mới kết thúc (không gian nhánh lên tới $\sim 6^{15}$), thực nghiệm công bằng (đo trung vị $3$ lần) chia hai tầng: Tầng~1 dùng $3$ kịch bản tàn cuộc $7\times 7$ (còn $1$ đến $2$~HP, tối đa $6$~ply) để cả bốn cấu hình duyệt hết tới nút kết thúc thật; Tầng~2 đánh giá trên đấu trường đầy máu $9\times 9$ và $11\times 11$ ở độ sâu $d \in \{2, 3, 4\}$.

\begin{figure}[t]
    \centering
    \includegraphics[width=0.94\columnwidth]{figures/task2_four_algo_comparison.png}
    \caption{Đối sánh số trạng thái duyệt và thời gian ra quyết định của $4$ cấu hình trên $3$ kịch bản Tầng~1 ($7\times 7$).}
    \label{fig:task2_bench}
\end{figure}

\begin{table}[t]
\centering
\caption{Đối Sánh 4 Cấu Hình Tầng 1 ($7\times 7$) Và Tầng 2 ($9\times 9$, $11\times 11$)}
\label{tab:tank}
\setlength{\tabcolsep}{4.5pt}
\begin{tabular}{lcccc}
\toprule
\textbf{Cấu hình thuật toán} & \textbf{$d$} & \textbf{Trạng thái} & \textbf{Cắt tỉa / TT} & \textbf{TG (ms)} \\
\midrule
\multicolumn{5}{l}{\textbf{Tầng 1: Tàn cuộc Đối đầu ($7\times 7$)}} \\
Minimax thuần & 6 & 30.278 & 0 / 0 & 984,23 \\
Alpha-Beta thuần & 6 & 2.213 & 539 / 0 & 79,22 \\
Heuristic Minimax & 4 & 1.004 & 0 / 0 & 74,69 \\
\textbf{Heuristic Alpha-Beta} & 4 & \textbf{34} & \textbf{17 / 2} & \textbf{2,86} \\
\midrule
\multicolumn{5}{l}{\textbf{Tầng 2: Đấu trường Cổ điển ($9\times 9$, đầy đủ HP)}} \\
Heuristic Minimax & 4 & 895 & 0 / 0 & 81,83 \\
\textbf{Heuristic Alpha-Beta} & 4 & \textbf{94} & \textbf{34 / 5} & \textbf{8,26} \\
\midrule
\multicolumn{5}{l}{\textbf{Tầng 2: Công thành Pháo đài ($11\times 11$, đầy đủ HP)}} \\
Heuristic Minimax & 4 & 1.478 & 0 / 0 & 161,06 \\
\textbf{Heuristic Alpha-Beta} & 4 & \textbf{328} & \textbf{84 / 22} & \textbf{38,99} \\
\bottomrule
\end{tabular}
\end{table}

\begin{figure}[t]
    \centering
    \includegraphics[width=0.94\columnwidth]{figures/task2_tier2_9x9_vs_11x11.png}
    \caption{Tăng trưởng trạng thái duyệt và thời gian ra quyết định trên đấu trường đầy máu $9\times 9$ và $11\times 11$ ở độ sâu $d \in \{2, 3, 4\}$.}
    \label{fig:task2_tier2}
\end{figure}

Theo Bảng~\ref{tab:tank}, Hình~\ref{fig:task2_bench} và Hình~\ref{fig:task2_tier2}, trên \emph{Tàn cuộc Đối đầu}, \texttt{AlphaBetaAgent} bảo toàn chính xác giá trị và nước đi tối ưu (\texttt{BẮN}) của \texttt{MinimaxAgent} nhưng giảm $13,7$ lần trạng thái ($30.278 \to 2.213$), còn \texttt{HeuristicAlphaBetaAgent ($d=4$)} chỉ duyệt $34$ trạng thái trong $2,86$~ms (giảm $890$ lần trạng thái, nhanh hơn $344$ lần). Trên Tầng~2 ở $d=4$, cấu hình tối ưu giảm $89,5\%$ trạng thái trên lưới $9\times 9$ ($8,26$~ms/lượt) và $77,8\%$ trên lưới $11\times 11$ ($38,99$~ms/lượt), đồng thời toàn thắng cả $3$ trận đấu đầy máu trên bản đồ \emph{Giao lộ Hỏa lực} ($9\times 9$) trước \texttt{Heuristic Minimax $d=2$} ($6/9$ so với $6/0$) và hai bot mẫu nhóm ngoài ($1/9$ so với $0/9$).

Giao diện \texttt{TankBattleArenaUI} trong \texttt{pygame\_arena.py} (Hình~\ref{fig:task2_ui}) dùng hoàn toàn đồ họa vector ($1160 \times 720$, không phụ thuộc tệp ảnh rời hay API riêng của Windows): phe \texttt{MAX} màu xanh ngọc, phe \texttt{MIN} màu đỏ gạch, tường gạch hiển thị $3$ nấc HP ($3 \to 2 \to 1$), vệt đạn nét đứt theo từng bước bay, chế độ Người chơi (\texttt{HumanController}) đối đầu AI, điều khiển chạy tự động hoặc từng bước, và cơ chế nạp động bot nhóm khác từ \texttt{external\_agents/} qua cả hai chuẩn kế thừa \texttt{BaseTankAgent} lẫn \texttt{DictAdapterTankAgent} (\texttt{get\_action(obs)}) được bảo vệ bởi lớp cách ly ngoại lệ \texttt{safe\_choose\_action()}.

\begin{figure}[t]
    \centering
    \fbox{\includegraphics[width=0.89\columnwidth]{figures/task2_arena_ui.png}}
    \caption{Giao diện PyGame vector \texttt{TankBattleArenaUI} ($1160 \times 720$) hiển thị nấc HP tường gạch, vệt đạn bay, nạp bot ngoài và thông số tìm kiếm.}
    \label{fig:task2_ui}
\end{figure}

\section{Nhiệm Vụ 3: Câu Đố Kakuro Dưới Dạng Bài Toán Thỏa Mãn Ràng Buộc (CSP)}

\subsection{Mô Hình CSP $\langle X, D, C \rangle$, Lan Truyền Ràng Buộc Và Heuristics}
Thư mục \texttt{source/task3/} gồm $4$ mô-đun OOP độc lập (\texttt{csp\_model.py}, \texttt{propagation.py}, \texttt{solver.py}, \texttt{board\_editor.py}) tách rời khỏi \texttt{visualizer\_ui.py}. Câu đố Kakuro được mô hình hóa thành $\mathcal{P} = \langle X, D, C \rangle$ \cite{simonis2008kakuro,mackworth1977consistency}: mỗi ô trắng là một biến \texttt{CellVariable} $X_{(r,c)}$ thuộc đúng một dãy ngang và một dãy dọc ($|X|=12$ trên $5\times 5$; $|X|=48$ trên $9\times 9$), miền khởi tạo $D(X_{(r,c)}) = \{1, \dots, 9\}$ (hoặc đơn trị cho chữ số cho trước), và mỗi đối tượng \texttt{RunConstraint} độ dài $k \in [1, 9]$, tổng $S \in [1, 45]$ áp đặt đồng thời $\text{AllDiff}$ cùng tổng chính xác $\sum X = S$. Mọi bảng hợp lệ đều thỏa bất biến tổng $\sum S_{\text{Across}} = \sum S_{\text{Down}}$ (kiểm tra tức thời qua \texttt{KakuroCSP.sum\_invariants()}: $60=60$ trên $5\times 5$ và $249=249$ trên $9\times 9$).

Lớp \texttt{KakuroSolver} phối hợp hai tầng lan truyền ràng buộc với các heuristic dẫn hướng tìm kiếm:
\begin{enumerate}
    \item \emph{Tiền xử lý Tổ hợp tổng (\texttt{SumPartitionCatalog})}: Tính sẵn $511$ tập con khác rỗng của $\{1..9\}$ theo khóa $(k, S)$ để giao miền ngang và dọc.
    \item \emph{Kiểm tra tiến (\texttt{ForwardChecker}) và AC-3 mở rộng (\texttt{ExtendedAC3Propagator})}: Duy trì nhất quán cung tổng quát (GAC) theo tổ hợp hỗ trợ kèm cận tổng phần dư chặt. Riêng pha tiền xử lý hai tầng đã cắt giảm $88,9\%$ tổng kích thước miền trên hai bảng đề bài, đưa $12/12$ ô ($5\times 5$) và $48/48$ ô ($9\times 9$) về đơn trị ($|D|=1$) ngay trước bước rẽ nhánh đầu tiên.
    \item \emph{Bộ ba heuristic MRV / Bậc / LCV}: Chọn biến có $|D(x)|$ nhỏ nhất (\emph{fail-first}), phá hòa theo số hàng xóm chưa gán lớn nhất (\emph{Degree}) và sắp xếp giá trị bằng ước lượng \texttt{ForwardChecker} $1$ bước (\emph{LCV}).
\end{enumerate}

\subsection{Thực Nghiệm 30 Lần Lặp Và Giao Diện Trực Quan Kèm Soạn Thảo}
Đo lặp $30$ lần độc lập sau warm-up (\texttt{record\_steps=False}) trên $4$ bảng JSON đạt độ chính xác nghiệm $100\%$ ở mọi cấu hình (Bảng~\ref{tab:kakuro}, Hình~\ref{fig:task3_bench}). Số liệu cho thấy rõ sự đánh đổi kinh điển giữa \emph{độ mạnh lan truyền} và \emph{chi phí mỗi nút}: \texttt{AC-3 mở rộng + MRV/Bậc/LCV} đạt đúng cận dưới lý thuyết $|X|$ nút và $0$ lần quay lui trên cả $4$ bảng (giảm $827,8$ lần số nút trên $5\times 5$ và $190,4$ lần trên $9\times 9$), trong khi \texttt{Kiểm tra tiến + MRV} nhanh nhất về thời gian thực thi ($0,61$~ms trên $5\times 5$, nhanh hơn $86,6$ lần; $6,61$~ms trên $9\times 9$, nhanh hơn $18,0$ lần) nhờ chi phí lan truyền cục bộ rất thấp.

\begin{table}[t]
\centering
\caption{Hiệu Năng Trung Bình Bộ Giải Kakuro CSP (30 Lần Chạy / Cấu Hình)}
\label{tab:kakuro}
\setlength{\tabcolsep}{5pt}
\begin{tabular}{lccc}
\toprule
\textbf{Chế độ giải} & \textbf{Số nút} & \textbf{Quay lui} & \textbf{TG TB (ms)} \\
\midrule
\multicolumn{4}{l}{\textbf{Bảng mẫu $5\times 5$ ($|X|=12$ biến)}} \\
Quay lui cơ bản & 9.933 & 1.097 & 52,72 \\
Kiểm tra tiến + MRV & 13 & 1 & \textbf{0,61} \\
AC-3 mở rộng + MRV/Bậc/LCV & \textbf{12} & \textbf{0} & 3,08 \\
\midrule
\multicolumn{4}{l}{\textbf{Bảng trung bình $6\times 6$ ($|X|=19$ biến)}} \\
Quay lui cơ bản & 6.145 & 671 & 38,89 \\
Kiểm tra tiến + MRV & 19 & 0 & \textbf{1,03} \\
AC-3 mở rộng + MRV/Bậc/LCV & \textbf{19} & \textbf{0} & 45,94 \\
\midrule
\multicolumn{4}{l}{\textbf{Bảng nâng cao $8\times 8$ ($|X|=41$ biến)}} \\
Quay lui cơ bản & 8.645 & 933 & 60,63 \\
Kiểm tra tiến + MRV & 63 & 22 & \textbf{3,85} \\
AC-3 mở rộng + MRV/Bậc/LCV & \textbf{41} & \textbf{0} & 71,20 \\
\midrule
\multicolumn{4}{l}{\textbf{Bảng phức tạp $9\times 9$ ($|X|=48$ biến)}} \\
Quay lui cơ bản & 9.141 & 988 & 118,83 \\
Kiểm tra tiến + MRV & 100 & 52 & \textbf{6,61} \\
AC-3 mở rộng + MRV/Bậc/LCV & \textbf{48} & \textbf{0} & 47,43 \\
\bottomrule
\end{tabular}
\end{table}

\begin{figure}[t]
    \centering
    \includegraphics[width=0.94\columnwidth]{figures/task3_csp_benchmark.png}
    \caption{Đối sánh số nút duyệt và thời gian giải trung bình ($30$ lần chạy, thang log) của $3$ cấu hình trên $4$ bảng Kakuro.}
    \label{fig:task3_bench}
\end{figure}

Giao diện PyGame \texttt{KakuroVisualizerUI} trong \texttt{visualizer\_ui.py} ($1160 \times 720$, Hình~\ref{fig:task3_ui}) chạy bộ giải trên luồng nền (\texttt{Thread}/\texttt{Queue}) với cờ hủy hợp tác \texttt{Event} (ném \texttt{SearchCancelled} tách biệt khỏi \texttt{UNSAT}), trực quan hóa rõ lưới ứng viên $3\times 3$, dấu gạch chéo đỏ lên ứng viên bị cắt tỉa, viền đậm $2$~px tại ô MRV đang xét, nền/viền đỏ nhạt khi quay lui và dấu $\times$ khi rỗng miền. Hệ thống tích hợp sẵn lớp \texttt{BoardEditor} hỗ trợ tạo bảng từ $3\times 3$ đến $9\times 9$, đổi loại ô tự đồng bộ gợi ý, nhập nhanh toàn bảng (\emph{Bulk Edit}), sinh bộ tổng ngẫu nhiên có nghiệm, lưu/mở JSON và nhận diện chính xác bảng vô nghiệm.

\begin{figure}[t]
    \centering
    \fbox{\includegraphics[width=0.89\columnwidth]{figures/task3_kakuro_ui.png}}
    \caption{Giao diện PyGame \texttt{KakuroVisualizerUI} ($1160 \times 720$) trực quan hóa miền ứng viên $3\times 3$, gạch chéo đỏ cắt tỉa và trình soạn thảo bảng.}
    \label{fig:task3_ui}
\end{figure}

\section{Đóng Góp Cá Nhân Và Tự Đánh Giá}

\subsection{Phân Công Và Mức Độ Hoàn Thành Cá Nhân}
\begin{itemize}
    \item \textbf{Nguyễn Văn Duy (52400010, Nhóm trưởng, hoàn thành 100\%)}: Xây dựng kiến trúc OOP chung và bộ quy chuẩn thiết kế giao diện PyGame đồng nhất dùng chung; quản lý nhánh Git, tích hợp liên thông và kiểm thử tương thích macOS 13.7.8; chuẩn hóa quy trình thực nghiệm cùng tập kiểm thử độc lập cho $3$ nhiệm vụ; biên tập báo cáo IEEE và video minh họa.
    \item \textbf{Lê Văn Quý (52400153, hoàn thành 100\%)}: Phụ trách Nhiệm vụ~1 (\texttt{base\_solver.py}, \texttt{board.py}, \texttt{cnf\_encoder.py}, \texttt{sat\_solver.py}, \texttt{min\_conflicts.py} với heuristic Tabu thích nghi, giao diện PyGame \texttt{ui\_nqueen.py} và sổ tay \texttt{experiments\_task1.ipynb}).
    \item \textbf{Huỳnh Thiên Đức (52400110, hoàn thành 100\%)}: Phụ trách Nhiệm vụ~2 (engine bất biến Zero-Sum, vật lý đạn $3$~ô, $4$ cấu hình tìm kiếm đối kháng, hàm lượng giá BFS né tường thép, đấu trường vector \texttt{pygame\_arena.py}, nạp bot nhóm ngoài và sổ tay \texttt{benchmark\_task2.ipynb}).
    \item \textbf{Lê Tiến Đạt (52400105, hoàn thành 100\%)}: Phụ trách Nhiệm vụ~3 (mô hình hóa Kakuro CSP, \texttt{SumPartitionCatalog}, Forward Checking \& AC-3 mở rộng, MRV/Bậc/LCV, giao diện đa luồng \texttt{visualizer\_ui.py}, \texttt{board\_editor.py} và sổ tay \texttt{experiments\_task3.ipynb}).
\end{itemize}

\subsection{Tự Đánh Giá Mức Độ Hoàn Thành Và Điểm Số}
Toàn bộ yêu cầu mô hình hóa, mã nguồn OOP tách rời Model-View, bộ ca kiểm thử tính đúng đắn cho toàn bộ ràng buộc lý thuyết lẫn các trường hợp biên của cả $3$ bài toán, ba giao diện PyGame đồng bộ và ba sổ tay Jupyter còn nguyên $100\%$ kết quả đầu ra đã hoàn thiện đầy đủ: Nhiệm vụ~1 ($3,0/3,0$), Nhiệm vụ~2 ($3,0/3,0$), Nhiệm vụ~3 ($3,0/3,0$) và Nhiệm vụ~4 ($1,0/1,0$). Tổng điểm tự đánh giá dự kiến: $\mathbf{10,0 / 10,0}$.

\section{Kết Luận}
Nhóm đã hoàn thiện toàn diện bốn nhiệm vụ học phần 503043 theo nguyên lý OOP và tương thích đa nền tảng macOS 13.7.8. Các thực nghiệm định lượng khẳng định rõ vai trò của heuristic và lan truyền ràng buộc: Tabu thích nghi đạt $100\%$ thành công và giảm tới $74,6\%$ bước sửa ở $N$-Queen; Alpha-Beta kết hợp lượng giá BFS né tường thép và bảng băm TT giảm tới $890$ lần trạng thái ở Đấu Tăng; AC-3 mở rộng cùng MRV/Bậc/LCV đưa số lần quay lui về $0$ trên mọi bảng Kakuro. Hệ thống ba giao diện PyGame đi kèm trực quan hóa đầy đủ thuật toán, sẵn sàng phục vụ trình diễn và bảo vệ vấn đáp.

\bibliographystyle{IEEEtran}
\bibliography{references}

\end{document}
```

---

## Phần 4. Mã Nguồn BibTeX Hoàn Chỉnh `references.bib` (Import Trực Tiếp Vào Overleaf)

```bibtex
@book{russell2020aima,
  author    = {Stuart J. Russell and Peter Norvig},
  title     = {Artificial Intelligence: A Modern Approach},
  edition   = {4th},
  publisher = {Pearson},
  year      = {2020}
}

@inproceedings{audemard2009glucose,
  author    = {Gilles Audemard and Laurent Simon},
  title     = {Predicting Learnt Clauses Quality in Modern {SAT} Solvers},
  booktitle = {Proc. 21st Int. Joint Conf. Artif. Intell. (IJCAI)},
  pages     = {399--404},
  year      = {2009}
}

@inproceedings{ignatiev2018pysat,
  author    = {Alexey Ignatiev and Antonio Morgado and Joao Marques-Silva},
  title     = {{PySAT}: A {Python} Toolkit for Prototyping with {SAT} Oracles},
  booktitle = {Proc. Int. Conf. Theory Appl. Satisfiability Testing (SAT)},
  pages     = {428--437},
  year      = {2018}
}

@article{minton1992minconflicts,
  author    = {Steven Minton and Mark D. Johnston and Andrew B. Philips and Philip Laird},
  title     = {Minimizing Conflicts: A Heuristic Repair Method for Constraint Satisfaction and Scheduling Problems},
  journal   = {Artificial Intelligence},
  volume    = {58},
  number    = {1--3},
  pages     = {161--205},
  year      = {1992}
}

@article{glover1989tabu,
  author    = {Fred Glover},
  title     = {Tabu Search---Part {I}},
  journal   = {ORSA Journal on Computing},
  volume    = {1},
  number    = {3},
  pages     = {190--206},
  year      = {1989}
}

@article{knuth1975alphabeta,
  author    = {Donald E. Knuth and Ronald W. Moore},
  title     = {An Analysis of Alpha-Beta Pruning},
  journal   = {Artificial Intelligence},
  volume    = {6},
  number    = {4},
  pages     = {293--326},
  year      = {1975}
}

@article{mackworth1977consistency,
  author    = {Alan K. Mackworth},
  title     = {Consistency in Networks of Relations},
  journal   = {Artificial Intelligence},
  volume    = {8},
  number    = {1},
  pages     = {99--118},
  year      = {1977}
}

@inproceedings{simonis2008kakuro,
  author    = {Helmut Simonis},
  title     = {Kakuro as a Constraint Problem},
  booktitle = {Proc. 7th Int. Workshop Constraint Modelling and Reformulation (ModRef)},
  year      = {2008}
}
```
