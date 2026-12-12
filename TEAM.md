# TEAM — Danh sách thành viên nhóm

**Bắt buộc:** giữ tệp `TEAM.md` ở thư mục gốc của fork nộp bài. Liệt kê đầy đủ mọi thành viên, **bao gồm nhóm trưởng**. Thêm hoặc bớt dòng cho đúng số người thực tế; không để dòng điền mẫu trong bản nộp.

- **Tên nhóm:** Con Chim Non
- **Nhóm trưởng:** Nguyễn Công Hoàn

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Nguyễn Công Hoàn | 2A202603972 | Nhóm trưởng | Chặng 1 (CP1) · Điều phối việc tìm nguồn và kiểm chứng nhận định, rà bằng chứng E1–E4 và chốt phạm vi chẩn đoán. |
| 2 | Nguyễn Việt Hưng | *(cần bổ sung)* | Workflow · Đo lường | Chặng 2 (CP2) · Thiết kế can thiệp cho A1–A2: AS-IS/TO-BE của W1–W2, phân công người–AI, bàn giao, kiểm soát ba thời điểm, lộ trình 30–60–90 và dashboard v1 (Khối B, chốt mốc quyết định). |
| 3 | Nguyễn Quang Thành | 2A202604085 | Đo lường và quyết định · Memo | Chặng 3 (CP3) · Hoàn thiện dashboard v2 (nối Khối A–B, lịch kỳ đo, luật quyết định v2), viết memo quyết định và soát rubric trước khi nộp. |

## INDIVIDUAL — Đóng góp của từng thành viên

Thêm một mục cho mỗi người trong bảng, kể cả nhóm trưởng. Ghi việc thực tế đã làm, không chỉ chép lại phân công ban đầu. Không cần tạo tệp riêng cho từng người.

### NguyenCongHoan-2A202603972

- **Công việc đã làm:** Yêu cầu tra cứu trước khi viết và chọn tình huống nhóm có thể tự kiểm chứng. Dùng Codex để tìm nguồn cho ba câu hỏi, đối chiếu năm nhận định trong các bản nháp và tổng hợp kết quả theo năm vùng chẩn đoán.
- **Minh chứng:** [Dashboard CP1](report/dashboard-v2.md) ghi lại truy vấn và nguồn ở E1, kết quả đối chiếu ở E2, cách kiểm tra số liệu và phạm vi áp dụng ở E3–E4.
- **Điều đã học:** Một liên kết mở được vẫn có thể chỉ dẫn đến bài nhắc lại nghiên cứu. Khi duyệt câu, cần đọc đúng đoạn gốc và kiểm tra cả chi tiết diễn giải lẫn số liệu.

### NguyenVietHung-MSSV *(cần bổ sung MSSV)*

- **Công việc đã làm:** Nối A1, A2 với hai thay đổi cụ thể: Phiếu nguồn bốn trường ở bước chọn nguồn của W1, và bước tách chi tiết kèm đoạn trích nguyên văn ở W2. Dùng Mollick để chốt bước nào người giữ quyết định. Vẽ AS-IS/TO-BE theo cùng đơn vị ca của CP1, đặt điều kiện bàn giao, hạn 24 giờ và đường lui. Thiết kế kiểm soát trước, trong và sau khi AI tạo đầu ra. Chạy thử luồng mới trên ba ca Q1, Q3, N5. Lập lộ trình 30–60–90 ngày, bổ sung M3–M5 và chốt ngưỡng, thứ tự ưu tiên cho quyết định Tiếp tục/Sửa/Dừng.
- **Minh chứng:** [Dashboard](report/dashboard-v2.md): mục *Thiết kế can thiệp · CP2*, *Khối B* và *Chốt mốc quyết định* (viết ở bản v1, CP3 nâng lên v2).
- **Điều đã học:** Một can thiệp kiểm duyệt ở W2 không làm đầu ra thô của AI tốt lên, nên cần đo tách đầu ra AI thô (M2) với đầu ra đã có người kiểm (M4). Baseline 3 câu hỏi và 5 nhận định đủ để chẩn đoán nhưng chưa đủ để chốt ngưỡng, nên phải lên kế hoạch đo baseline mở rộng trước khi bật luồng mới.

### NguyenQuangThanh-2A202604085

- **Công việc đã làm:** Chuyển dashboard từ v1 sang v2. Thêm bảng nối từng dòng A1, A2 với chỉ số chính và chỉ số đối trọng ở Khối B. Lập lịch kỳ đo B1–B2 và K1–K3 để gắn mốc 30, 60, 90 với kỳ đo cụ thể. Sửa luật quyết định ở ba điểm: tách "tạm tắt" khỏi "Dừng một phần", gộp hành động khi xấu của M1 và M2 vào quy tắc, và viết lại điều kiện bật lại sau khi Dừng. Áp luật vào dữ liệu hiện có để chốt quyết định Sửa có điều kiện. Viết memo quyết định, lần vết A1, A2 qua M# đến memo để kiểm tính nhất quán và soát rubric.
- **Minh chứng:** [Dashboard v2](report/dashboard-v2.md): mục *Nối Khối A với Khối B*, *Lịch kỳ đo*, *Chốt mốc quyết định · v2*, *Áp luật vào thời điểm hiện tại*. [Memo quyết định](report/decision-memo.md).
- **Điều đã học:** Một chỉ số chỉ dùng được khi có quy tắc kích hoạt hành động của nó. Ở bản v1, hành động khi M1 và M2 xấu nằm trong Khối B nhưng chưa có quy tắc nào gọi tới. Khi chưa có dữ liệu sau can thiệp, quyết định đúng là Sửa có điều kiện. Không nên Tiếp tục chỉ vì mẫu nhỏ trông có vẻ ổn.
