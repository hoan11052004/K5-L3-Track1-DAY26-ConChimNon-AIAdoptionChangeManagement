# Memo quyết định · Con Chim Non

**Gửi:** Nguyễn Công Hoàn (nhóm trưởng, người quyết định) · **Phạm vi:** Codex có tìm kiếm web dùng trong W1 (tìm nguồn) và W2 (kiểm chứng nhận định) của nhóm Con Chim Non · **Chi tiết:** [Dashboard Hành Động v2](dashboard-v2.md)

## Quyết định: **Sửa**, là đề xuất có điều kiện

Nhóm tiếp tục dùng Codex nhưng không giữ cách làm hiện tại. Nhóm đo baseline mở rộng trong 30 ngày đầu, sau đó chuyển W1–W2 sang luồng TO-BE dưới dạng pilot. **Chưa mở rộng.** Đây là đề xuất dựa trên mẫu chẩn đoán CP1, chưa phải kết quả pilot, vì luồng mới chưa chạy và mọi chỉ số sau can thiệp đều `Chưa đo`.

## 1 · Triệu chứng và nguyên nhân

Người viết trong nhóm **phải tra lại nguồn trước khi dùng được trích dẫn**. Hai nguyên nhân gốc đang được xử lý:

- **A1 · W1, bước chọn nguồn.** Nhóm chỉ kiểm từ khóa và việc trang có mở được hay không. Cách kiểm này bỏ qua câu hỏi kết quả có *trực tiếp* báo cáo điều cần dẫn hay không.
- **A2 · W2, bước duyệt câu.** Nhóm chỉ kiểm điểm số và đường dẫn. Cách kiểm này bỏ lọt phần diễn giải vượt quá đoạn gốc.

## 2 · Bằng chứng và framework

- **E1:** 3/3 liên kết mở được nhưng chỉ 2/3 kết quả đầu trả lời trực tiếp câu hỏi. Ở Q3, kết quả đầu chỉ là bài nhắc lại nghiên cứu Asthana, phải truy tiếp mới tới bài gốc (E4).
- **E2:** giữ 4/5 nhận định, sửa 1/5. Ở N5, bản nháp diễn giải đại từ "them" thành "tài liệu", trong khi đoạn trích không nói vật được gửi là gì.
- Mẫu này **quá nhỏ để chốt ngưỡng**, chỉ đủ để định vị lỗi.
- **Framework.** Chuỗi kiểm soát tin cậy cho thấy hai lỗi nằm ở **hai bước khác nhau**, nên cần hai điểm kiểm riêng. Mollick quyết định **không bước nào để ở mức Automated**, và mỗi bước Delegated phải có người kiểm có tên vai trò.

## 3 · Can thiệp chính

| A# | Thay đổi tại bước | Người phụ trách | Coi là xong khi |
|---|---|---|---|
| A1 | **Phiếu nguồn bốn trường** ở W1: công trình gốc, loại nguồn trực tiếp hay nhắc lại, vị trí đoạn, trạng thái. Nguồn nhắc lại được truy tiếp tối đa hai lượt trước khi bàn giao. | Người tìm nguồn. Nguyễn Việt Hưng dựng phiếu và mẫu prompt. | Phiếu đủ bốn trường. Đoạn ghi trong phiếu mở được và thuộc đúng công trình gốc. |
| A2 | **Tách chi tiết kèm đoạn trích nguyên văn** ở W2. Chi tiết không có đoạn trích bị chặn. Thêm QA lấy mẫu sau duyệt. | Người rà (không phải người viết câu). Người QA kiểm lại sau duyệt. | Mọi chi tiết có đoạn trích, hoặc đã bị bỏ hay thu hẹp. Người viết đã duyệt câu cuối. |

Khi AI sai hoặc không đủ căn cứ, ca có đường lui:

- **W1:** ca được ghi *Thiếu nguồn* hoặc *Giới hạn truy cập*, và người tìm tìm thủ công.
- **W2:** câu chuyển sang *Tạm loại*, và nhóm trưởng chốt tranh chấp.
- **Hạn bàn giao:** 24 giờ. **Hạn đóng lỗi:** 48 giờ.

## 4 · Căn cứ quyết định

| Chỉ số | Hiện có | Ngưỡng | Đọc thế nào |
|---|---|---|---|
| M4 · lỗi sau duyệt (sản phẩm) | `Chưa đo` | 0 lỗi nghiêm trọng. Với lỗi diễn giải, mẫu QA dưới 20 câu phải có 0 câu lỗi. Từ 20 câu trở lên, tỷ lệ câu lỗi ≤ 5%. | Có lỗi nghiêm trọng thì **Dừng** ngay bước liên quan. Nếu chỉ vượt ngưỡng lỗi diễn giải, **Sửa** và rà lại toàn bộ câu đã duyệt trong kỳ. |
| M3 · bàn giao đạt điều kiện (workflow) | `Chưa đo` | ≥ 95% | Cho biết điểm kiểm ở W1 có được làm thật không. |
| M2 · đầu ra AI thô đủ căn cứ (sản phẩm) | 4/5 = 80% (mẫu CP1) | ≥ 90% | Cùng chiều với Sửa, nhưng mẫu chưa đủ để kết luận. |
| M1 · ca phải truy thêm nguồn (workflow) | 1/3 ≈ 33,3% (mẫu CP1) | ≤ 20% | Cùng chiều với Sửa, nhưng mẫu chưa đủ để kết luận. |
| M5 · thời gian trung vị một ca W1 (đối trọng) | `Chưa đo` | Không vượt baseline mở rộng quá 50% | Chặn việc thêm kiểm soát làm W1 chậm quá mức. |

**Lý do chính:** mẫu hiện có (3 câu hỏi, 5 nhận định) nhỏ hơn mức tối thiểu của một kỳ (10 câu hỏi, 15 nhận định). Vì vậy luật quyết định rơi vào **quy tắc 3 · Sửa**. Nếu chỉ số trái chiều, nhóm ưu tiên **M4 > M3 > M2 > M1 > M5**. Tốc độ (M5) hay lượt dùng Codex không bù được cho chất lượng chưa đạt.

**Điều làm đổi quyết định:**

- **Dừng:** có lỗi nghiêm trọng ở M4, hoặc phát hiện trích dẫn bịa.
- **Dừng một phần:** một loại lỗi vẫn lặp sau hai lần sửa mẫu prompt.
- **Tiếp tục pilot:** M1–M5 đạt target ở cả K2 và K3, tức hai kỳ 2 tuần liên tiếp.
- **Mở rộng** vào ngày 90 nếu nhóm vẫn đủ điều kiện Tiếp tục pilot theo quy tắc 4 và đã có người vận hành QA theo quy tắc 5. Nếu đạt quy tắc 4 nhưng chưa có người vận hành QA, nhóm tiếp tục pilot trong phạm vi hiện tại.

## 5 · Việc tiếp theo

| Việc | Người làm | Hạn (ngày triển khai) | Kiểm lại bằng |
|---|---|---|---|
| Lập bảng tính ba trang (Phiếu nguồn, Nhật ký nhận định, Nhật ký lỗi) và mẫu prompt W1/W2 | Nguyễn Việt Hưng | Ngày 3 | Nhóm trưởng mở bảng và thử ghi một ca mẫu Q1 |
| Đo baseline mở rộng theo quy trình cũ: ≥ 10 câu hỏi, ≥ 15 nhận định, cùng M5 và một lượt QA cho M4 | Nguyễn Việt Hưng | Ngày 28 | Số ca ghi trong bảng đủ mẫu tối thiểu |
| Kiểm đồng thuận: người viết và một người rà độc lập phân loại cùng 10 nhận định | Nguyễn Công Hoàn điều phối | Ngày 28 | Đạt ≥ 8/10. Dưới mức này thì viết lại tiêu chí kèm ví dụ N1–N5 trước khi pilot. |
| Chốt mốc 30: bật TO-BE hoặc kéo dài baseline thêm một kỳ | Nguyễn Công Hoàn | Ngày 30 | Điều kiện chặng 0–30 trong lộ trình |
| Xét luật quyết định cuối mỗi kỳ K1–K3 và ghi kết luận vào dashboard | Nguyễn Việt Hưng tổng hợp, Nguyễn Công Hoàn quyết định | Ngày 44, 58, 74 | Bảng *Chốt mốc quyết định · v2* |
| Chốt người vận hành QA và quyết định giữ hay mở rộng TO-BE | Nguyễn Công Hoàn | Ngày 90 | Quy tắc 4 và 5 |

## Ghi chú sử dụng AI

- **Chẩn đoán (CP1):** nhóm dùng Codex để tìm nguồn và đối chiếu nhận định. Kết quả được kiểm bằng cách mở đúng đoạn gốc, như ghi ở E1–E4.
- **CP3:** nhóm dùng Claude Code để rà dashboard với rubric, tìm chỗ thiếu nhất quán và soạn nháp phần v2 cùng memo này. Các điểm đã chỉnh gồm: tách "tạm tắt" khỏi "Dừng một phần", gộp hành động khi xấu của M1 và M2 vào luật quyết định, và viết lại điều kiện bật lại sau khi Dừng.
- **Kiểm lại:** nhóm đối chiếu từng mã M#, ngưỡng và mẫu số trong memo với Khối B và lộ trình của dashboard.
- **Nguồn số liệu.** E1 và E2 cung cấp kết quả quan sát ban đầu của M1 và M2. Nhóm đề xuất cỡ mẫu tối thiểu, ngưỡng quyết định, thời hạn xử lý và lịch triển khai. Các chỉ số chưa có kết quả thực tế được ghi `Chưa đo`.
