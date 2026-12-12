# Dashboard Hành Động v2 · Con Chim Non

> **Trạng thái bản v2 (CP3).** Chẩn đoán dựa trên mẫu đã đo ở CP1: 3 câu hỏi W1 và 5 nhận định W2. Can thiệp là **thiết kế pilot, chưa chạy**, nên chưa có số đo sau can thiệp. **Quyết định hiện tại: Sửa, là đề xuất có điều kiện.** Nhóm giữ Codex ở W1–W2, đo baseline mở rộng rồi chạy luồng TO-BE dưới dạng pilot và chưa mở rộng. Căn cứ nằm ở [Chốt mốc quyết định · v2](#chốt-mốc-quyết-định--v2). Memo tóm tắt ở [decision-memo.md](decision-memo.md).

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
| A1 | Phải truy thêm một bài mới tìm được quan sát cần dẫn. | Workflow | W1 · Chọn nguồn | E1 và E4 cho thấy Q3 khớp tên tác giả trong danh mục tham khảo. Chỉ kiểm tra từ khóa và khả năng mở trang sẽ bỏ qua việc kết quả có trực tiếp báo cáo quan sát hay không. | Chuỗi kiểm soát tin cậy, bước chọn nguồn. Người tìm ghi tên công trình và đoạn trả lời câu hỏi. Chỉ bàn giao khi đã mở được đoạn đó hoặc đánh dấu còn thiếu nguồn. | M1, M3, M5 |
| A2 | Câu có trích dẫn vẫn cần sửa trước khi dùng. | Tin cậy | W2 · Duyệt câu | E2, N5 cho thấy bản nháp đã diễn giải đại từ thành một vật cụ thể khi ngữ cảnh còn thiếu. Kiểm tra điểm số và đường dẫn vẫn bỏ lọt phần diễn giải này. | Chuỗi kiểm soát tin cậy, bước duyệt đầu ra. Người rà so từng chi tiết với đoạn gốc, bỏ phần suy diễn và gửi câu sửa cho người viết duyệt. | M2, M4 |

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

## Thiết kế can thiệp · CP2

Phần này viết ở CP2 (phút 40–80). Đây là **thiết kế pilot, chưa chạy**. Số trong phần này chỉ gồm baseline đã đo ở CP1 (E1, E2) và ngưỡng đề xuất. Số chưa đo ghi rõ `Chưa đo` kèm người đo và cách đo.

### Nối nguyên nhân với thay đổi

| A# | Thay đổi chính tại bước | Người thực hiện | Điều kiện coi là hoàn thành | Việc hỗ trợ, không phải giải pháp chính | Chỉ số |
|---|---|---|---|---|---|
| A1 | **W1 · bước chọn nguồn.** Thay việc “mở kết quả đầu tiên” bằng **Phiếu nguồn** bắt buộc có bốn trường: (1) tên công trình gốc, (2) loại nguồn: *trực tiếp* hay *nhắc lại*, (3) vị trí đoạn trả lời (trang, mục, hình), (4) trạng thái: *Đủ căn cứ*, *Thiếu nguồn* hoặc *Giới hạn truy cập*. Nguồn *nhắc lại* phải được truy tiếp qua danh mục tham khảo, tối đa hai lượt, trước khi bàn giao. | Người tìm nguồn (người viết đang giữ câu hỏi) | Phiếu đủ bốn trường. Nếu trạng thái là *Đủ căn cứ*, đoạn ở trường (3) mở được và thuộc công trình ở trường (1). | Mẫu prompt W1 yêu cầu Codex trả về công trình gốc, vị trí đoạn và ghi rõ khi chỉ tìm thấy bài nhắc lại. | M1, M3, M5 |
| A2 | **W2 · bước đối chiếu.** Tách mỗi nhận định thành các **chi tiết** (chủ thể, con số, đơn vị hoặc nhóm so sánh, hành động và đối tượng). Codex đặt đoạn trích nguyên văn cạnh từng chi tiết. Chi tiết không có đoạn trích bị đánh dấu *suy diễn* và không được đi tiếp nếu chưa bỏ hoặc thu hẹp. | Người rà, không phải người viết câu đó | Mọi chi tiết có đoạn trích nguyên văn hoặc đã bị bỏ hay thu hẹp. Kết luận *Giữ / Sửa / Tạm loại* được ghi vào Nhật ký nhận định và người viết đã duyệt câu cuối. | QA lấy mẫu sau duyệt (M4) để biết lỗi có lọt vào báo cáo hay không. | M2, M4 |

### Phân công người–AI · Mollick

**Lý do chọn thêm Mollick.** Chuỗi kiểm soát tin cậy ở CP1 chỉ ra *nơi* đặt điểm kiểm (bước chọn nguồn và bước duyệt đầu ra). Mollick trả lời câu hỏi còn lại: ở từng bước, *ai giữ quyết định*. Kết quả thay đổi thiết kế theo hai cách. Thứ nhất, **không bước nào được để ở mức Automated**, vì N5 cho thấy đầu ra nghe hợp lý vẫn có chi tiết thiếu căn cứ (1/5 nhận định trong mẫu CP1). Thứ hai, hai bước Codex làm đều ở mức Delegated, nên mỗi bước cần một người kiểm có tên vai trò và một điều kiện chuyển (xem phần Bàn giao).

| Workflow · bước | Mức | AI làm gì | Người giữ quyết định | Căn cứ đặt ranh giới |
|---|---|---|---|---|
| W1 · Viết câu hỏi và từ khóa | Just Me | Không tham gia | Người viết | Câu hỏi quyết định phạm vi điều báo cáo sẽ khẳng định. |
| W1 · Tìm và đề xuất nguồn | Delegated | Codex tìm trên web, đề xuất công trình gốc và vị trí đoạn | Người tìm mở đoạn và điền Phiếu nguồn | E1, Q3: kết quả đầu có thể chỉ là bài nhắc lại nghiên cứu. |
| W1 · Kết luận nguồn đủ căn cứ | Just Me | Không tham gia | Người tìm | Việc xác nhận nguồn trực tiếp cần người đã đọc đoạn gốc. |
| W2 · Tách chi tiết và gắn đoạn trích | Delegated | Codex tách chi tiết và trích nguyên văn | Người rà kiểm từng cặp chi tiết–đoạn trích | Việc lặp lại, dễ kiểm, nhưng AI có thể gắn đoạn không khớp. |
| W2 · Kết luận Giữ / Sửa / Tạm loại | Just Me | Codex chỉ được đề xuất | Người rà quyết định, người viết duyệt câu cuối | E2, N5: diễn giải đại từ thành vật cụ thể vẫn qua được kiểm tra điểm số và đường dẫn. |
| Tranh chấp giữ hay loại | Just Me | Không tham gia | Nhóm trưởng | Đã chốt trong phạm vi CP1. |
| Kiểm liên kết còn mở được | Ứng viên Automated ở mốc 90 ngày | Chưa áp dụng | Người tìm | Rủi ro thấp và dễ kiểm, nhưng hiện không phải điểm nghẽn: CP1 mở được 3/3 liên kết. |

### AS-IS và TO-BE

Giữ nguyên đơn vị ca của CP1: **W1 tính một ca cho mỗi câu hỏi, W2 tính một ca cho mỗi nhận định**. Điểm bắt đầu và kết thúc không đổi, nên số trước và sau so sánh được.

**W1 · Tìm nguồn gốc cho câu hỏi nghiên cứu**

| Mục so sánh | AS-IS · trước can thiệp | TO-BE · sau can thiệp |
|---|---|---|
| Bắt đầu, kết thúc | Người viết nhận câu hỏi cần dẫn nguồn. Xong khi tìm được nguồn trực tiếp hoặc ghi chưa tìm thấy. | Giữ nguyên. Ca xong khi Phiếu nguồn có trạng thái cuối và đã bàn giao. |
| Từng bước | Người viết giao câu hỏi → Codex tìm trên web → mở kết quả đầu và kiểm đoạn liên quan → truy tiếp nếu người tìm thấy cần. | (1) Người viết ghi câu hỏi vào Phiếu nguồn → (2) Codex tìm theo mẫu prompt W1 → (3) người tìm mở đoạn, phân loại *trực tiếp/nhắc lại* → (4) nếu *nhắc lại*, truy qua danh mục tham khảo tối đa hai lượt → (5) điền trạng thái và bàn giao. **Bước thay đổi: (3)–(4)**, xử lý A1. |
| Bàn giao | Đường dẫn chuyển cho người viết ngay khi trang mở được. Không có điều kiện kiểm việc nguồn có trực tiếp trả lời câu hỏi hay không. | **Kích hoạt:** phiếu đủ bốn trường. **Người chuyển:** người tìm. **Người nhận:** người viết. **Thông tin tối thiểu:** Phiếu nguồn. **Hạn:** 24 giờ từ lúc nhận câu hỏi. **Quá hạn:** câu hỏi chuyển sang *Thiếu nguồn*, người viết không viết nhận định đó và báo nhóm trưởng ở buổi tổng hợp kế tiếp. |
| Đường lui | Không có quy định. Ca Q3 được truy tiếp vì người tìm tự quyết định. | **Codex không truy cập được nguồn:** ghi *Giới hạn truy cập*, tìm thủ công qua trang tác giả, arXiv hoặc Google Scholar. **Sau hai lượt vẫn không có nguồn trực tiếp:** ghi *Thiếu nguồn*, không viết câu. **Codex đưa nguồn không tồn tại hoặc không chứa đoạn đã nêu:** loại kết quả, ghi vào Nhật ký lỗi loại “nguồn sai”, tìm thủ công. |

**W2 · Kiểm chứng nhận định trong bản thảo**

| Mục so sánh | AS-IS · trước can thiệp | TO-BE · sau can thiệp |
|---|---|---|
| Bắt đầu, kết thúc | Người rà nhận một câu đã có trích dẫn. Xong khi câu có kết luận. | Giữ nguyên. Ca xong khi kết luận đã ghi vào Nhật ký nhận định và người viết đã duyệt câu cuối. |
| Từng bước | Codex đối chiếu cả câu với đoạn gốc → đánh dấu chi tiết lệch → đề xuất giữ, sửa hoặc tạm loại → người viết duyệt cách diễn đạt. Việc kiểm tập trung vào điểm số và đường dẫn. | (1) Codex tách nhận định thành chi tiết và gắn đoạn trích nguyên văn → (2) người rà mở nguồn, kiểm từng cặp; chi tiết *suy diễn* bị bỏ hoặc thu hẹp → (3) người rà ghi kết luận → (4) người viết duyệt câu cuối → (5) nếu tranh chấp, chuyển nhóm trưởng. **Bước thay đổi: (1)–(2)**, xử lý A2. |
| Bàn giao | Kết quả gửi người viết. Không có hạn phản hồi và không ghi ai đã rà. | **W1 → W2:** nhận định chỉ vào W2 khi Phiếu nguồn ở trạng thái *Đủ căn cứ*. **Người rà → người viết:** câu sửa kèm đoạn trích, hạn 24 giờ. **Người viết không đồng ý → nhóm trưởng:** chốt ở buổi tổng hợp kế tiếp. **Quá hạn hoặc chưa chốt:** câu ở trạng thái *Tạm loại* và không vào bản nộp. |
| Đường lui | Không có trạng thái chờ. Câu chưa rõ vẫn có thể nằm lại trong bản nháp. | **Codex gắn đoạn trích không có thật hoặc không khớp:** người rà tự đối chiếu thủ công và ghi Nhật ký lỗi. **Ngữ cảnh thiếu, như N5:** thu hẹp câu về đúng điều đoạn trích nói. **Nguồn không mở được:** trả ca về W1. |

**Nơi ghi dữ liệu.** Nhóm dùng một bảng tính chung có ba trang: *Phiếu nguồn* (W1), *Nhật ký nhận định* (W2) và *Nhật ký lỗi*. Các trang chỉ chứa mã ca, URL công khai, vị trí đoạn, kết luận, thời điểm và vai trò người làm. Không chứa dữ liệu cá nhân hay tài liệu nội bộ.

### Kiểm soát ở ba thời điểm

| Thời điểm | Kiểm soát | Owner | Dấu hiệu theo dõi | Khi không đạt |
|---|---|---|---|---|
| Trước khi AI xử lý | Chỉ đưa vào Codex câu hỏi, nhận định và nguồn công khai. Không đưa dữ liệu cá nhân hay tài liệu nội bộ chưa được duyệt. Ghi ngày truy cập nguồn vì kết quả tìm kiếm thay đổi theo thời điểm. Câu không có trích dẫn không vào W2. | Người tìm (W1), người rà (W2) | Phiếu có trường ngày truy cập. Số câu không có trích dẫn bị trả về W1. | Chặn trước khi gửi Codex, trả ca về W1. |
| Khi có đầu ra AI | W1: Phiếu nguồn đủ bốn trường và đoạn mở được. W2: mọi chi tiết có đoạn trích nguyên văn. **Câu nghe hợp lý nhưng không có đoạn trích thì bị chặn**, không đi tiếp. | Người tìm (W1), người rà (W2) | M3 (W1), M2 (W2) | W1: truy tiếp hoặc ghi *Thiếu nguồn*. W2: sửa hoặc *Tạm loại*. |
| Sau khi dùng đầu ra | **QA lấy mẫu:** mỗi kỳ đo, một người QA không viết và không rà câu đó chọn ngẫu nhiên 20% nhận định đã duyệt, tối thiểu 5 câu, kiểm lại từ đầu. Lỗi ghi vào Nhật ký lỗi (mã ca, loại lỗi, vai trò người phát hiện, ngày). Nhóm trưởng đóng lỗi trong 48 giờ bằng cách sửa câu hoặc gỡ khỏi báo cáo. **Một loại lỗi lặp từ 2 lần trong một kỳ** thì tắt bước Codex tương ứng (W1 tìm thủ công, W2 người rà đối chiếu thủ công) cho đến khi sửa mẫu prompt và đo lại. | Người QA, nhóm trưởng | M4, Nhật ký lỗi | Áp dụng quy tắc Dừng hoặc Sửa ở mục Chốt mốc quyết định. |

### Chạy thử thiết kế trên ba ca CP1

Lần lại ba ca có sẵn qua luồng TO-BE để kiểm tra mỗi ca đi đâu và ai quyết định. Đây là **kiểm tra trên giấy**, không phải kết quả pilot.

| Loại ca | Ca CP1 | Đi qua TO-BE thế nào | Người quyết định |
|---|---|---|---|
| Ca chuẩn | Q1, N1 | Codex trả BCG Exhibit 1. Người tìm phân loại *trực tiếp*, vị trí trang PDF 3, phiếu *Đủ căn cứ*, bàn giao. N1 vào W2: các chi tiết “40%”, “nhiệm vụ sáng tạo sản phẩm” và “so với nhóm không dùng GPT-4” đều có đoạn trích, kết luận *Giữ trong phạm vi thí nghiệm*. | Người tìm, người rà |
| Ca thiếu dữ liệu | Q3 | Kết quả đầu là bài nhắc lại Asthana ở tài liệu tham khảo số 1, nên phân loại *nhắc lại*. Lượt truy thứ nhất tới Asthana và cộng sự, mục 5.2.1, cho phiếu *Đủ căn cứ*. Nếu bài gốc không mở được sau hai lượt, phiếu ghi *Giới hạn truy cập* hoặc *Thiếu nguồn* và người viết không viết câu về P04. | Người tìm; nhóm trưởng nếu có tranh chấp |
| Ca AI sai nghe hợp lý | N5 | Tách chi tiết: “người nói ở Hình 3” có đoạn trích; “gửi tài liệu” chỉ ứng với đại từ “them”, nên bị đánh dấu *suy diễn* và bị chặn. Người rà thu hẹp thành câu đã sửa ở E2, người viết duyệt. Nếu người viết vẫn muốn giữ chữ “tài liệu”, nhóm trưởng chốt; chưa chốt thì câu ở trạng thái *Tạm loại*. | Người rà, người viết, nhóm trưởng |

### Lộ trình 30–60–90 ngày

Ngày 30/60/90 là mốc triển khai đề xuất trong nhóm, không phải hạn nộp lab. **Kỳ đo là 2 tuần.** Ngưỡng dùng ở các mốc giống ngưỡng trong Khối B.

| Chặng | Việc phải xong | Phụ trách | Dữ liệu xem tại mốc | Điều kiện qua mốc | Nếu không qua |
|---|---|---|---|---|---|
| 0–30 ngày | Lập ba trang ghi dữ liệu và mẫu prompt W1/W2. **Đo baseline mở rộng theo quy trình hiện tại** trên ít nhất 10 câu hỏi và 15 nhận định, gồm cả thời gian (M5) và một lượt QA (M4). **Kiểm đồng thuận** (vùng Con người còn thiếu dữ liệu): người viết và một người rà độc lập phân loại cùng 10 nhận định. Bật TO-BE sau khi có baseline. | Nguyễn Việt Hưng: luồng, bảng ghi, mẫu prompt, đo baseline. Nguyễn Công Hoàn: duyệt phạm vi, chốt ngưỡng. | Baseline M1, M2, M4, M5; số nhận định hai người phân loại giống nhau. | Baseline đủ mẫu. Hai người phân loại giống nhau ở ít nhất 8/10 nhận định. Không có sự cố buộc Dừng. | Thiếu mẫu: kéo dài thêm một kỳ, chưa bật TO-BE. Đồng thuận dưới 8/10: viết lại tiêu chí Giữ/Sửa/Tạm loại kèm ví dụ N1–N5 rồi kiểm lại trước khi pilot. |
| 31–60 ngày | Chạy TO-BE trong hai kỳ đo. QA lấy mẫu mỗi kỳ, đóng lỗi, chỉnh mẫu prompt khi lỗi lặp. | Người tìm và người rà luân phiên trong nhóm. Nguyễn Việt Hưng tổng hợp chỉ số. Nguyễn Công Hoàn đóng lỗi, chốt tranh chấp. | M1–M5 của hai kỳ, Nhật ký lỗi. | Kỳ cuối chặng đủ mẫu và đạt mọi target ở Khối B. | Chưa đạt: áp dụng quy tắc Sửa, rà ca lỗi theo A1 hoặc A2, chạy thêm một kỳ. Có lỗi nghiêm trọng: áp dụng quy tắc Dừng cho phần liên quan. |
| 61–90 ngày | So với baseline. Quyết định có giữ TO-BE cho báo cáo tiếp theo của nhóm không. Chốt người vận hành bảng ghi và QA. Xem xét bước kiểm liên kết có đủ điều kiện Automated không. | Nguyễn Công Hoàn quyết định. Nguyễn Việt Hưng báo cáo số liệu. | M1–M5 của cả ba kỳ TO-BE so với baseline mở rộng. | Đạt mọi target ở hai kỳ liên tiếp, có người vận hành QA. | Chất lượng chưa đạt: giữ pilot ở trạng thái Sửa, không mở rộng. Sau hai lần sửa mẫu prompt mà lỗi W2 vẫn lặp: dừng dùng Codex ở W2, giữ W1. |

## Khối B · Đo lường và quyết định · v2

Bản v1 viết ở CP2. Bản v2 ở CP3 giữ nguyên định nghĩa, công thức và ngưỡng của M1–M5 để số trước và sau so sánh được. Bản v2 thêm ba phần: bảng nối Khối A với Khối B, lịch kỳ đo, và luật quyết định đã gộp các hành động khi xấu của từng chỉ số. **Chưa có giá trị nào sau can thiệp.** Mọi số dưới đây là baseline mẫu CP1 hoặc ngưỡng đề xuất.

Baseline CP1 chỉ có 3 câu hỏi và 5 nhận định, quá nhỏ để chốt ngưỡng, nên mỗi chỉ số có thêm **baseline mở rộng** đo trong chặng 0–30 ngày. **Kỳ đo 2 tuần. Mẫu tối thiểu mỗi kỳ: 10 câu hỏi W1 hợp lệ và 15 nhận định W2.** Dưới mức này ghi “Chưa đủ dữ liệu” và không ra quyết định Tiếp tục. Mẫu số bằng 0 cũng ghi “Chưa đủ dữ liệu”, không ghi 0%. Ca *Giới hạn truy cập* được ghi riêng, không tính vào mẫu số. Dashboard không dùng lượt mở Codex làm chỉ số vì lượt dùng không cho biết trích dẫn có đúng hay không.

| Mã | Cấp và định nghĩa | Công thức và đơn vị | Baseline | Target và ngưỡng | Dữ liệu đo | Owner và hành động nếu xấu |
|---|---|---|---|---|---|---|
| M1 | Workflow · W1 · Tỷ lệ ca phải truy thêm nguồn | Số câu hỏi mà kết quả đầu của Codex chưa trực tiếp trả lời, phải mở nguồn khác / tổng câu hỏi hợp lệ × 100% | E1 · 1/3 ≈ 33,3% (mẫu CP1). Baseline mở rộng: `Chưa đo`; Nguyễn Việt Hưng đo trên ít nhất 10 câu hỏi trong 0–30 ngày. | Chiều tốt: giảm. **Target ≤ 20%** ở kỳ đủ mẫu từ mốc 60 ngày. Cao hơn target thì Sửa. | Phiếu nguồn: loại nguồn của kết quả đầu, URL đầu, URL bổ sung. Tổng hợp mỗi kỳ. | Nguyễn Việt Hưng sửa mẫu prompt W1 (thêm tên công trình, tác giả, yêu cầu nguồn gốc). Hai kỳ liên tiếp không giảm: chỉ dùng Codex để lập danh sách ứng viên, người tìm tự chọn nguồn. |
| M2 | Sản phẩm · W2 · Tỷ lệ nhận định AI có đủ căn cứ ngay ở bản nháp (đầu ra AI thô, đo trước bước người rà) | Số nhận định được giữ nguyên / tổng nhận định AI được rà × 100% | E2 · 4/5 = 80% (mẫu CP1). Baseline mở rộng: `Chưa đo`; đo trên ít nhất 15 nhận định trong 0–30 ngày. | Chiều tốt: tăng. **Target ≥ 90%** ở kỳ đủ mẫu từ mốc 60 ngày. Thấp hơn target thì Sửa. | Nhật ký nhận định: bản trước sửa, chi tiết, đoạn trích, kết luận. Tổng hợp mỗi kỳ. | Người rà phân loại chi tiết lỗi. Nguyễn Việt Hưng sửa mẫu prompt W2 (trích nguyên văn, không thay đại từ bằng vật cụ thể). Dưới baseline mở rộng hai kỳ liên tiếp: chuyển bước tách chi tiết cho người rà làm thủ công. |
| M3 | Workflow · W1 · Tỷ lệ ca bàn giao đạt điều kiện chuyển | Số ca W1 bàn giao có Phiếu nguồn đủ bốn trường, đoạn ở trường (3) mở được và thuộc công trình ở trường (1) / tổng ca W1 đã bàn giao × 100% | `Chưa đo`. CP1 chưa dùng Phiếu nguồn. Đo từ kỳ đầu TO-BE; người QA kiểm lại phiếu. | Chiều tốt: tăng. **Target ≥ 95%.** Thấp hơn target thì Sửa. | Phiếu nguồn và kết quả QA kiểm lại phiếu. Tổng hợp mỗi kỳ. | Người tìm bổ sung phiếu thiếu trước khi người viết dùng nguồn. Nguyễn Công Hoàn trả các ca thiếu về W1. Lỗi lặp do một trường khó điền: Nguyễn Việt Hưng sửa mẫu phiếu. |
| M4 | Sản phẩm · W2 · Tỷ lệ nhận định đã duyệt vẫn còn lỗi khi QA (đầu ra đã có người kiểm) | Số nhận định QA phát hiện có chi tiết thiếu căn cứ / số nhận định được QA × 100%. Đếm riêng **lỗi nghiêm trọng**: nguồn không tồn tại, số liệu hoặc đơn vị sai, gán sai tác giả hay nhóm so sánh. | `Chưa đo`. Một lượt QA trên bản báo cáo theo quy trình cũ trong 0–30 ngày, sau đó mỗi kỳ TO-BE. | Chiều tốt: giảm. **Lỗi nghiêm trọng = 0.** Lỗi diễn giải: kỳ QA dưới 20 câu thì không được có ca nào; kỳ QA từ 20 câu thì ≤ 5%. | Nhật ký lỗi và danh sách câu được chọn QA ngẫu nhiên. Mỗi kỳ. | Có lỗi nghiêm trọng: Nguyễn Công Hoàn áp dụng quy tắc Dừng. Lỗi diễn giải vượt ngưỡng: người rà kiểm lại toàn bộ câu đã duyệt trong kỳ, Nguyễn Việt Hưng bổ sung ví dụ vào tiêu chí. |
| M5 | Workflow · W1 · Thời gian trung vị một ca W1 (chỉ số đối trọng) | Số phút từ lúc ghi câu hỏi vào Phiếu nguồn đến lúc bàn giao; lấy trung vị theo kỳ. Ca *Giới hạn truy cập* tính riêng. | `Chưa đo`. Nguyễn Việt Hưng đo theo quy trình cũ trong 0–30 ngày. | Chiều tốt: không tăng nhiều. **Target: không vượt baseline mở rộng quá 50%.** Vượt mức này thì Sửa. | Phiếu nguồn: giờ bắt đầu, giờ bàn giao. Mỗi kỳ. | Nguyễn Việt Hưng xem bước nào tốn thời gian và rút gọn phiếu, **không bỏ kiểm soát chất lượng**. M5 xấu nhưng M3, M4 đạt thì vẫn chỉ Sửa, không Dừng. |

### Nối Khối A với Khối B

Mỗi dòng A có ít nhất một chỉ số cấp workflow hoặc cấp sản phẩm, kèm một chỉ số đối trọng để phát hiện tác dụng phụ. Mã M nào được nhắc ở đây cũng có trong bảng đo phía trên.

| A# | Can thiệp được đo | Chỉ số chính | Chỉ số đối trọng | Nếu chỉ số chính tốt | Nếu chỉ số chính xấu |
|---|---|---|---|---|---|
| A1 · W1 chọn nguồn | Phiếu nguồn bốn trường, truy tiếp tối đa hai lượt, mẫu prompt W1 | **M3** (workflow): điểm kiểm ở bước chọn nguồn có được làm thật không. **M1** (workflow): kết quả đầu của Codex có trực tiếp trả lời câu hỏi thường hơn không. | **M5**: thời gian một ca W1 không tăng quá 50% so với baseline mở rộng | Nguồn *nhắc lại* không lọt sang W2, người viết không phải tra lại nguồn. Đây là dấu hiệu triệu chứng giảm ở W1. | M3 dưới target: kiểm soát chưa được làm, trả ca về W1 (quy tắc 3). M1 hai kỳ liên tiếp không giảm: thu hẹp vai trò Codex ở W1 (quy tắc 2). |
| A2 · W2 duyệt câu | Tách chi tiết, đoạn trích nguyên văn cạnh từng chi tiết, QA lấy mẫu | **M2** (sản phẩm): đầu ra AI thô có đủ căn cứ ngay ở bản nháp không. **M4** (sản phẩm): đầu ra đã có người kiểm còn lọt lỗi không. | **M5** không áp dụng cho W2. Đối trọng của W2 là đọc M2 cạnh M4: M2 tốt nhưng M4 xấu nghĩa là người rà đang duyệt quá dễ. | Câu có trích dẫn không còn phải sửa sau duyệt. Đây là dấu hiệu triệu chứng giảm ở W2. | M4 có lỗi nghiêm trọng: Dừng (quy tắc 1). M2 dưới baseline mở rộng hai kỳ liên tiếp: chuyển bước tách chi tiết về thủ công (quy tắc 2). |

**Giới hạn khi đọc M1.** Phiếu nguồn không làm kết quả đầu của Codex tốt hơn. Phiếu chỉ chặn nguồn *nhắc lại* trước khi bàn giao, và tác dụng đó đo bằng M3. M1 chỉ giảm khi mẫu prompt W1 có tác dụng. Vì vậy M1 xấu nhưng M3 đạt nghĩa là luồng vẫn an toàn nhưng tốn công truy tiếp, nên chỉ cần Sửa mẫu prompt chứ không cần Dừng.

### Lịch kỳ đo

Ngày tính từ lúc nhóm bắt đầu triển khai, không phải ngày làm lab. Mỗi kỳ dài 2 tuần. Trước khi xem số, ghi số ca, ngày bắt đầu và ngày kết thúc của kỳ vào bảng tính chung. Quy tắc đếm ca và loại trừ giữ đúng như mục *Triệu chứng và đơn vị quan sát*.

| Kỳ | Ngày | Luồng chạy | Đo gì | Xét quyết định |
|---|---|---|---|---|
| B1 | 1–14 | AS-IS | M1, M2, M5 trên ca mới | Không xét. Baseline chưa đủ mẫu thì chạy tiếp B2. |
| B2 | 15–28 | AS-IS | Gộp với B1 thành **baseline mở rộng** (tối thiểu 10 câu hỏi, 15 nhận định). Một lượt QA theo quy trình cũ cho M4. Kiểm đồng thuận trên 10 nhận định. | **Mốc 30:** bật TO-BE nếu qua điều kiện của chặng 0–30 trong lộ trình. |
| K1 | 31–44 | TO-BE | M1–M5, Nhật ký lỗi | Quy tắc 1–3 cuối kỳ. Không xét Tiếp tục. |
| K2 | 45–58 | TO-BE | M1–M5, Nhật ký lỗi | **Mốc 60:** qua chặng nếu K2 đủ mẫu và đạt mọi target. |
| K3 | 61–74 | TO-BE | M1–M5, Nhật ký lỗi | Quy tắc 4 nếu K2 và K3 đều đạt. |
| Tổng hợp | 75–90 | TO-BE tiếp tục | So M1, M2, M4, M5 với baseline mở rộng. Đối chiếu M3 với ngưỡng 95% từ K1. | **Mốc 90** · Xác nhận quy tắc 4 trước khi xét quy tắc 5. |

## Chốt mốc quyết định · v2

Xét quy tắc 1–3 theo thứ tự và áp dụng quy tắc đầu tiên có điều kiện kích hoạt. Nếu cả ba đều không kích hoạt, xét quy tắc 4 khi có kết quả K2 và K3. **Tại ngày 90, nếu vẫn đủ điều kiện Tiếp tục pilot theo quy tắc 4, xét tiếp quy tắc 5.** Nếu chưa có người vận hành QA, nhóm tiếp tục pilot trong phạm vi hiện tại.

**Khi chỉ số trái chiều, ưu tiên M4 > M3 > M2 > M1 > M5.** Nếu thời gian xử lý giảm nhưng bản nháp phải sửa nhiều hơn hoặc còn lỗi sau duyệt, nhóm quyết định theo M2 và M4.

So với v1, bản v2 sửa ba điểm:

1. **Tách "tạm tắt" khỏi "Dừng một phần".** Ở phần *Kiểm soát ở ba thời điểm*, khi một loại lỗi lặp từ 2 lần trong kỳ, bước Codex đó bị **tạm tắt** ngay. Đây là hành động trong nhánh Sửa. Bước đó chỉ bị **Dừng một phần** khi lỗi vẫn lặp sau hai lần sửa mẫu prompt.
2. **Gộp hành động khi xấu của M1 và M2 vào quy tắc 2**, để mỗi hành động trong Khối B đều có một quy tắc kích hoạt.
3. **Điều kiện bật lại sau khi Dừng** được viết lại. Khi một bước Codex đã tắt thì không đo được lỗi của bước đó, nên phải chạy một kỳ thử lại với QA toàn bộ.

| Thứ tự ưu tiên | Điều kiện kích hoạt | Thời điểm xét | Hành động | Người thực hiện | Kiểm tra lại |
|---|---|---|---|---|---|
| 1 · Dừng | Có lỗi nghiêm trọng ở M4, hoặc phát hiện trích dẫn bịa trong bản đã duyệt | Ngay khi phát hiện, không chờ cuối kỳ | Gỡ phần liên quan khỏi báo cáo, rà thủ công toàn bộ nguồn của phần đó, tắt bước Codex liên quan. Các bước không liên quan vẫn chạy. | Nguyễn Công Hoàn | Trước khi phát hành lại. Chỉ bật lại khi đã ghi nguyên nhân vào Nhật ký lỗi, đã sửa mẫu prompt hoặc phiếu, và một kỳ thử lại đủ mẫu có **QA 100% nhận định** không có lỗi nghiêm trọng. |
| 2 · Dừng một phần hoặc thu hẹp | (a) Một loại lỗi vẫn lặp từ 2 lần trong kỳ sau hai lần sửa mẫu prompt cho bước đó. (b) M2 dưới baseline mở rộng hai kỳ liên tiếp. (c) M1 không giảm so với baseline mở rộng trong hai kỳ liên tiếp. | Cuối kỳ | (a) Dừng dùng Codex ở bước đó, quay về cách làm thủ công. Bước còn lại vẫn chạy TO-BE. (b) Người rà tự tách chi tiết, Codex chỉ gợi ý đoạn trích. (c) Codex chỉ lập danh sách nguồn ứng viên, người tìm tự chọn nguồn. | Nguyễn Công Hoàn quyết định, Nguyễn Việt Hưng sửa luồng và bảng ghi | Mốc 90 ngày. Muốn dùng lại Codex ở bước đó phải bắt đầu lại từ baseline của bước đó. |
| 3 · Sửa | Chưa đủ mẫu; hoặc bất kỳ chỉ số nào trong M1, M2, M3, M5 chưa đạt target; hoặc lỗi diễn giải ở M4 vượt ngưỡng; hoặc một bước đang bị tạm tắt | Cuối mỗi kỳ 2 tuần | Rà ca lỗi theo A1 (W1) hoặc A2 (W2), sửa phiếu hoặc mẫu prompt, đo lại một kỳ. Chưa đủ mẫu thì kéo dài kỳ, không kết luận. | Người tìm và người rà; Nguyễn Việt Hưng tổng hợp | Cuối kỳ kế tiếp |
| 4 · Tiếp tục pilot | Đủ mẫu, M1–M5 đều đạt target và không có sự cố buộc Dừng | Hai kỳ liên tiếp (sớm nhất là K2 và K3) | Tiếp tục dùng luồng TO-BE trong nhóm. | Nguyễn Công Hoàn | Mốc 90 ngày |
| 5 · Mở rộng | Vẫn đạt quy tắc 4 và đã có người vận hành QA | Ngày 90, sau khi xét quy tắc 4 | Áp dụng TO-BE cho báo cáo tiếp theo của nhóm. | Nguyễn Công Hoàn | Kỳ đầu tiên của báo cáo mới |

**Áp luật cho hai trường hợp trái chiều.**

- **M5 tốt, M2 xấu.** Một ca nhanh hơn nhưng bản nháp phải sửa nhiều hơn. Áp quy tắc 3 theo A2 và không coi tốc độ là lý do để Tiếp tục.
- **M1 đạt, M3 dưới target.** Kết quả đầu tốt hơn nhưng phiếu không kiểm được. Áp quy tắc 3 theo A1, vì M3 đứng trên M1 trong thứ tự ưu tiên.

### Áp luật vào thời điểm hiện tại

| Điều kiện | Giá trị hiện có | Quy tắc áp dụng |
|---|---|---|
| Lỗi nghiêm trọng ở M4 | Chưa đo. CP1 chưa chạy QA. | Chưa kích hoạt quy tắc 1. |
| Đủ mẫu mỗi kỳ (10 câu hỏi, 15 nhận định) | Mẫu CP1 chỉ có 3 câu hỏi và 5 nhận định. | **Quy tắc 3 · Sửa:** chưa đủ dữ liệu, không kết luận Tiếp tục. |
| M1, M2 so với target | Mẫu CP1: M1 1/3 ≈ 33,3% (target ≤ 20%), M2 4/5 = 80% (target ≥ 90%). Mẫu quá nhỏ để coi là kết quả đo. | Cùng chiều với quyết định Sửa. Không dùng để khẳng định thất bại. |
| M3 · Bàn giao đạt điều kiện | `Chưa đo` | Bắt đầu từ K1 (ngày 31–44), khi áp dụng Phiếu nguồn. Kiểm tra mỗi kỳ TO-BE. |
| M4 · Lỗi sau duyệt | `Chưa đo` | Thực hiện một lượt QA trong B2 để lập baseline, sau đó QA mỗi kỳ TO-BE. |
| M5 · Thời gian trung vị một ca W1 | `Chưa đo` | Ghi thời gian trong B1 và B2 để lập baseline, sau đó so sánh từng kỳ TO-BE. |

**Kết luận hiện tại: Sửa, là đề xuất có điều kiện, không phải kết quả pilot.** Nhóm chuyển W1–W2 sang luồng TO-BE theo lịch kỳ đo. Quyết định đổi sang Dừng ngay khi có lỗi nghiêm trọng ở M4. Quyết định chỉ chuyển sang Tiếp tục pilot khi K2 và K3 đều đạt mọi target.
