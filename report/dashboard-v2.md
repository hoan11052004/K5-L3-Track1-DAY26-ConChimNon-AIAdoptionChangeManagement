# Dashboard Hành Động v2 · Con Chim Non

## Phạm vi

**Dự án — Kiểm chứng nguồn trong báo cáo học tập.** Thành viên nhóm Con Chim Non dùng **OpenAI Codex có tìm kiếm web** để tìm tài liệu và kiểm tra trích dẫn. Mục tiêu là để người đọc có thể mở đúng nguồn và xác minh từng nhận định. Người viết chịu trách nhiệm về câu đưa vào báo cáo. Nhóm trưởng quyết định giữ hay loại nội dung còn tranh luận.


| Mã và tên | Điểm bắt đầu | Đầu vào | Các bước chính hiện tại | Đầu ra và điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|
| W1 · Tìm nguồn gốc cho câu hỏi nghiên cứu | Người viết nhận câu hỏi cần dẫn nguồn. | Câu hỏi, từ khóa, tên tác giả hoặc tổ chức nếu biết. | Người viết giao câu hỏi → Codex tìm trên web → mở kết quả đầu tiên và kiểm tra đoạn liên quan → truy tiếp tài liệu gốc nếu cần. | Người viết nhận đường dẫn, tác giả hoặc tổ chức và vị trí trả lời câu hỏi. Xong khi tìm được nguồn trực tiếp hoặc ghi rõ chưa tìm thấy. | Tài liệu nội bộ, nội dung cần quyền truy cập riêng. |
| W2 · Kiểm chứng nhận định trong bản thảo | Người rà nhận một câu đã có trích dẫn, kể cả câu do thành viên khác viết. | Câu cần kiểm và tài liệu công khai được dẫn. | Codex đối chiếu câu với đoạn gốc → đánh dấu chi tiết lệch → đề xuất giữ, sửa hoặc tạm loại. Người viết duyệt cách diễn đạt. | Người viết nhận kết quả kèm vị trí nguồn và câu sửa nếu cần. Ca rà xong khi có kết luận cho câu đã giao. | Ý kiến cá nhân, câu không có trích dẫn chuyển sang W1. |

### Triệu chứng và đơn vị quan sát

**Người viết phải tra lại nguồn trước khi có thể dùng trích dẫn trong báo cáo.** Ở W1, dấu hiệu là phải mở thêm bài gốc vì kết quả đầu chỉ nhắc đến nghiên cứu. Ở W2, dấu hiệu là phải sửa một chi tiết trong câu vì đoạn được dẫn chưa chứng minh chi tiết đó. Phép kiểm ghi nhận một trường hợp ở mỗi bước (E1, E2).

- **W1** tính một ca cho mỗi câu hỏi. Mở thêm trang, đổi từ khóa hoặc truy ngược tài liệu tham khảo vẫn thuộc cùng ca. Đánh giá kết quả đầu tiên trước khi truy tiếp.
- **W2** tính một ca cho mỗi nhận định. Một câu sửa nhiều lần vẫn tính một ca. Giữ khi mọi chi tiết đều có căn cứ, sửa khi có thể thu hẹp câu, tạm loại nếu chưa xác minh được ý chính.
- Mẫu chọn có chủ đích từ các tài liệu đã dùng trong phiên. Hai workflow có mẫu số riêng. Kết quả chỉ mô tả lần kiểm tra này.

## Chẩn đoán · Quét năm vùng

| Vùng | Trạng thái | Tín hiệu đã thấy | Điều chưa biết và cách kiểm |
|---|---|---|---|
| Sẵn sàng | Có tín hiệu | Mở được cả ba kết quả đầu tiên của W1. | Kiểm tra lại quyền truy cập khi đổi nguồn hoặc thời điểm. |
| Workflow | Có tín hiệu | Câu hỏi Q3 cần truy từ danh mục tham khảo sang bài gốc. | Ghi thời gian và số lần mở thêm nguồn ở lần rà tiếp theo. |
| Con người | Chưa đủ dữ liệu | Nhóm trưởng yêu cầu tra cứu trước khi viết và rà lại bằng chứng. | Cần người viết và người rà độc lập phân loại cùng một câu để biết họ có thống nhất tiêu chí hay không. |
| Tin cậy | Có tín hiệu | Nhận định N5 thêm một chi tiết mà đoạn trích không nêu. | Kiểm tra bản sau khi sửa để biết lỗi có lọt vào báo cáo cuối không. |
| Đo lường | Có tín hiệu | Có số ca W1 và W2, có quy tắc đếm và vị trí nguồn. | Chưa có kỳ đo sau can thiệp. Lặp lại trên câu hỏi và nhận định mới có độ khó tương đương. |

## Khối A · Chẩn đoán và can thiệp

| A# | Triệu chứng | Vùng | Workflow | Bằng chứng và nguyên nhân gốc | Framework và can thiệp | Chỉ số liên kết |
|---|---|---|---|---|---|---|
| A1 | Phải truy thêm một bài mới tìm được quan sát cần dẫn. | Workflow | W1 · Chọn nguồn | E1 và E4 cho thấy Q3 khớp tên tác giả trong danh mục tham khảo. Chỉ kiểm tra từ khóa và khả năng mở trang sẽ bỏ qua việc kết quả có trực tiếp báo cáo quan sát hay không. | Chuỗi kiểm soát tin cậy, bước chọn nguồn. Người tìm ghi tên công trình và đoạn trả lời câu hỏi. Chỉ bàn giao khi đã mở được đoạn đó hoặc đánh dấu còn thiếu nguồn. | M1 |
| A2 | Câu có trích dẫn vẫn cần sửa trước khi dùng. | Tin cậy | W2 · Duyệt câu | E2, N5 cho thấy bản nháp đã diễn giải đại từ thành một vật cụ thể khi ngữ cảnh còn thiếu. Kiểm tra điểm số và đường dẫn vẫn bỏ lọt phần diễn giải này. | Chuỗi kiểm soát tin cậy, bước duyệt đầu ra. Người rà so từng chi tiết với đoạn gốc, bỏ phần suy diễn và gửi câu sửa cho người viết duyệt. | M2 |

**Lý do chọn framework.** Lỗi ở Q3 xuất hiện khi chọn tài liệu, còn lỗi N5 xuất hiện khi diễn giải một tài liệu đã tìm đúng. Hai điểm kiểm cần đặt ở hai bước khác nhau. Dữ liệu chưa đủ để quy nguyên nhân cho kỹ năng của cả nhóm hoặc khẳng định một bước rà luôn bị bỏ qua.

### E1 · Ba lượt tìm nguồn của W1

Mỗi dòng ghi truy vấn thực tế và kết quả đầu tiên trả về trong phiên. Kiểm tra bằng cách mở tài liệu và tìm vị trí trả lời câu hỏi. Thứ tự tìm kiếm có thể thay đổi, nên khi tái kiểm cần dùng cả liên kết đã ghi.

| Ca và câu hỏi | Truy vấn | Kết quả đầu tiên và kết luận |
|---|---|---|
| Q1 · GPT-4 ảnh hưởng thế nào đến hai loại nhiệm vụ tại BCG? | `site:bcg.com 2023 GPT-4 creative product innovation 40 23 diversity` | [BCG, Exhibit 1, trang PDF 3](https://web-assets.bcg.com/pdf-src/prod-live/how-people-create-and-destroy-value-with-gen-ai.pdf#page=3) so sánh trực tiếp hai nhóm. **Đạt.** |
| Q2 · Người tham gia đánh giá thế nào về đầu việc thiếu ngữ cảnh trong Hình 3? | `site:microsoft.com research More to Meetings CSCW 2017 figure 3 manual transcription` | [Microsoft Research, More to Meetings, trang 2212](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/03/CSCW2017.pdf#page=5) có điểm và phản hồi ngay dưới ví dụ. **Đạt.** |
| Q3 · Người tham gia P04 gặp khó khăn gì khi xem phần tóm tắt nổi bật trong nghiên cứu của Asthana? | `site:arxiv.org Asthana highlights recap system P04 context` | [Bài về ghi chú có AI hỗ trợ, trang PDF 26](https://arxiv.org/pdf/2509.03392#page=26) dẫn Asthana ở tài liệu tham khảo số 1. **Cần truy tiếp** đến bài gốc ở E4. |

**Kết quả W1.** Mở được 3/3 liên kết. Có 2/3 kết quả đầu trực tiếp trả lời câu hỏi. Một ca cần truy tiếp. Đây là kết quả kiểm tra lựa chọn nguồn trong phiên, chưa đo thời gian sinh viên thực hiện.

### E2 · Năm nhận định của W2

Ba câu đầu lấy từ bản đề xuất chủ đề BCG. Hai câu sau lấy từ phần đối chiếu nghiên cứu trong bản nháp trước. Bảng ghi lại ý cần kiểm để có thể rà độc lập sau khi đổi đề tài.

| Mã | Nhận định từ bản nháp | Đối chiếu nguồn | Kết luận |
|---|---|---|---|
| N1 | Nhóm dùng GPT-4 đạt hiệu suất cao hơn 40% ở nhiệm vụ sáng tạo sản phẩm. | [BCG, Exhibit 1](https://web-assets.bcg.com/pdf-src/prod-live/how-people-create-and-destroy-value-with-gen-ai.pdf#page=3) dùng nhóm không dùng GPT-4 làm đối chứng. | Giữ trong phạm vi thí nghiệm. |
| N2 | Hiệu suất giải quyết vấn đề kinh doanh thấp hơn 23% so với đối chứng. | [BCG, Exhibit 1](https://web-assets.bcg.com/pdf-src/prod-live/how-people-create-and-destroy-value-with-gen-ai.pdf#page=3) ghi mức giảm tương đối cho nhiệm vụ này. | Giữ. |
| N3 | Độ đa dạng ý tưởng của nhóm dùng GPT-4 thấp hơn 41%. | [BCG, trang PDF 12](https://web-assets.bcg.com/pdf-src/prod-live/how-people-create-and-destroy-value-with-gen-ai.pdf#page=12) đo sự đa dạng giữa người tham gia ở nhiệm vụ sáng tạo. | Giữ ở cấp nhóm. |
| N4 | Người tham gia ở Hình 2 xác nhận đúng việc cần làm và chấm 4/5. | [More to Meetings, Hình 2](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/03/CSCW2017.pdf#page=5) ghi phản hồi và điểm của một người. | Giữ. |
| N5 | Người nói ở Hình 3 nhắc đến việc gửi tài liệu. | [More to Meetings, Hình 3](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/03/CSCW2017.pdf#page=5) dùng đại từ “them”. Đoạn trích chưa xác định vật được gửi. | Sửa thành “Người nói nhắc đến việc đã gửi thứ gì đó, nhưng đoạn trích thiếu ngữ cảnh để xác định cụ thể.” |

**Kết quả W2.** Giữ 4/5 nhận định trong đúng phạm vi nguồn, sửa 1/5, tạm loại 0/5. N5 thiếu căn cứ cho một từ cụ thể. Phần còn lại của phát ngôn vẫn có thể sử dụng sau khi sửa.

### E3 · Kiểm tra đơn vị và nhóm đối chứng

Với N1–N3, nhóm so sánh là người tham gia cùng loại nhiệm vụ, không dùng GPT-4 trong thí nghiệm tháng 5–6/2023. Mức tăng 40% và giảm 23% mô tả hiệu suất ở hai nhiệm vụ khác nhau. Mức giảm 41% mô tả độ đa dạng ý tưởng giữa người tham gia. Các tỷ lệ này thuộc nghiên cứu BCG. [Báo cáo BCG](https://www.bcg.com/publications/2023/how-people-create-and-destroy-value-with-gen-ai)

Khi đối chiếu N2, bài báo khoa học còn báo cáo chênh lệch về khả năng đưa ra lời giải đúng. Giữ nguyên tên thước đo và nguồn của từng kết quả để tránh thay mức giảm hiệu suất bằng mức giảm tỷ lệ trả lời đúng. [Dell’Acqua và cộng sự, Organization Science, phần tóm tắt](https://pubsonline.informs.org/doi/10.1287/orsc.2025.21838)

### E4 · Kiểm tra phạm vi áp dụng

- **Q3.** Bài gốc nghiên cứu người dự họp sử dụng hệ thống tóm tắt bằng mô hình ngôn ngữ. P04 mở phần ngữ cảnh của một đầu việc nhưng ba lượt phát biểu chưa đủ để hiểu vì sao nhóm chọn bộ dữ liệu nhỏ hơn. Đây là chi tiết cần tìm khi truy từ bài về công cụ ghi chú sang công trình gốc. [Asthana và cộng sự, mục 5.2.1](https://arxiv.org/html/2307.15793)
- **N4–N5.** Nghiên cứu năm 2017 dùng người chép lời và chọn phát ngôn thủ công. Hình 2–3 cho phép kiểm chứng cách bản nháp mô tả phản hồi của người dự họp. Không thể từ đó suy ra tỷ lệ lỗi của Codex hay hành vi của sinh viên Con Chim Non. [More to Meetings, phần phương pháp](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/03/CSCW2017.pdf#page=2)

E3 và E4 kiểm tra sâu các ca đã nêu ở E1 và E2. Mẫu số vẫn là ba câu hỏi và năm nhận định.

## Khối B · Đo lường và quyết định

Khung dự kiến cho CP2. Mẫu CP1 là lần kiểm tra ban đầu. Khi so sánh trước và sau, người tổng hợp dùng cùng quy tắc chọn ca, ghi riêng ca bị giới hạn truy cập và ghi “Chưa đủ dữ liệu” khi mẫu số bằng 0.

| Mã | Cấp và định nghĩa | Công thức và đơn vị | Baseline | Target và ngưỡng | Dữ liệu đo | Owner và hành động nếu xấu |
|---|---|---|---|---|---|---|
| M1 | Workflow · W1 · Tỷ lệ ca phải truy thêm nguồn | Số câu hỏi cần mở nguồn khác để có căn cứ trực tiếp / tổng câu hỏi hợp lệ × 100% | E1 · 1/3 ≈ 33,3% trong mẫu CP1 | Càng thấp càng tốt. Chốt ngưỡng ở CP2. | Mỗi câu hỏi ghi truy vấn, URL đầu, vị trí căn cứ và URL bổ sung. | Người tìm kiểm tra lại từ khóa, tên công trình và đoạn trả lời. |
| M2 | Sản phẩm · W2 · Tỷ lệ nhận định AI có đủ căn cứ ngay ở bản nháp | Số nhận định được giữ nguyên / tổng nhận định AI được rà × 100% | E2 · 4/5 = 80% trong mẫu CP1 | Càng cao càng tốt. Chốt ngưỡng ở CP2. | Mỗi câu ghi bản trước sửa, nguồn, đoạn đối chiếu và kết luận. | Người rà khoanh chi tiết thiếu căn cứ, sửa hoặc loại trước khi duyệt. |

## Chốt mốc quyết định

Quy tắc dự kiến cho CP2. Nhóm trưởng chốt ngưỡng và kỳ đo trước khi thử quy trình mới. Ưu tiên tính xác thực của nội dung khi M1 và M2 trái chiều.

| Thứ tự ưu tiên | Điều kiện | Hành động | Người thực hiện | Kiểm tra lại |
|---|---|---|---|---|
| Dừng | Phát hiện trích dẫn bịa trong bản đã duyệt | Tạm dừng sử dụng phần liên quan và rà toàn bộ nguồn của phần đó. | Nhóm trưởng | Trước khi phát hành lại |
| Sửa | Chưa đủ mẫu hoặc chỉ số dưới yêu cầu | Rà lại ca lỗi theo A1 hoặc A2 và đo lại. | Người tìm nguồn và người rà | Cuối kỳ kế tiếp |
| Tiếp tục | Đủ mẫu, cả hai chỉ số đạt ngưỡng và không có sự cố buộc dừng | Tiếp tục thử nghiệm trong nhóm. | Nhóm trưởng | Cuối kỳ kế tiếp |
