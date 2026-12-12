# Dashboard Hành Động v2 · Nhóm ConChimNon

> **Trạng thái:** Checkpoint 1 (phút 0–40): Phạm vi + Chẩn đoán. Các phần Khối A (can thiệp), AS-IS/TO-BE, Khối B, lộ trình 30–60–90 làm ở Checkpoint 2–3.
>
> **Ký hiệu:** ✅ đã có bằng chứng kiểm được · ⏳ chưa đo, đã có cách đo · ❓ giả thuyết, chưa đủ dữ liệu.
> Mọi số trong tệp này lấy từ lịch sử commit công khai của repo lab; không có số ước lượng. Bằng chứng ghi theo **vai trò** (chủ CP1, chủ CP2…), không ghi tên.

---

## 0 · Phạm vi

| Mục | Nội dung |
|---|---|
| **Công cụ AI** | **ChatGPT** (bản chat), chức năng soạn nháp nội dung và đối chiếu với rubric cho phần bài được giao. |
| **Nhóm người dùng chính** | 4 thành viên nhóm ConChimNon khi làm **lab nhóm Track 1** (mỗi người giữ một CP). |
| **Người quyết định / nhận đầu ra** | Trưởng nhóm: chốt bản nộp và gửi link. Người chấm: nhận bản nộp, chấm theo rubric. |
| **Mục tiêu công việc** | Nộp **một bản bài nhóm nhất quán và đủ hồ sơ** trước 23:59 ngày lab. Một lab được coi là xong khi commit cuối trên nhánh mặc định không còn mâu thuẫn giữa các CP và đạt đủ checklist nộp. *Mục tiêu không phải “dùng ChatGPT nhiều hơn”.* |
| **Ngoài phạm vi** | Bài cá nhân; phần lập trình; công cụ AI khác (một thành viên dùng Claude cho CP3 ở Day 25: chỉ ghi nhận, không phân tích); việc chấm và sửa sau khi đã nộp. |

### Workflow

| Mã | Tên | Điểm bắt đầu | Đầu vào | Các bước chính hiện tại (AI ở đâu) | Đầu ra / điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|---|
| **W1** | Chia CP và chốt bối cảnh chung | Trưởng nhóm fork repo đề | README, RUBRIC, đề từng CP | Trưởng nhóm fork → nhóm nhận CP theo người → ghi phân công vào `TEAM.md`. *Chưa quan sát được AI ở bước này.* | Mỗi CP có một chủ; kết thúc khi `TEAM.md` có phân công | Chọn đề tài dự án (đã có từ lab trước) |
| **W2** | Soạn phần CP được giao với ChatGPT | Chủ CP nhận CP của mình | Đề CP, rubric, nội dung CP trước (nếu đã có) | Chủ CP đưa đề + rubric vào ChatGPT → sửa bản nháp → commit tệp `report/...` của CP | Tệp CP trên nhánh mặc định; kết thúc khi commit lần đầu | Phần code; CP soạn bằng công cụ khác |
| **W3** | Ghép bài và tự kiểm trước nộp | Khi CP cuối được commit | Toàn bộ tệp CP, `TEAM.md`, checklist trong `SUBMISSION.md` | Người làm CP sau đọc lại CP trước → sửa cho khớp → điền nốt `TEAM.md` → trưởng nhóm nộp link. *AI chỉ được khai báo “đối chiếu với rubric” trong CP của từng người, không dùng cho đối chiếu toàn bài.* | Commit cuối trước hạn + link trên LMS | Sửa sau hạn |

**Bước bị vướng:** W3, bước *đối chiếu chéo giữa các CP và với checklist nộp*.

### Triệu chứng quan sát được

> Ở **W3** của lab nhóm Day 25 (11/12/2026), **nội dung CP đã commit phải sửa lại để khớp với CP làm sau**, và **bản nộp cuối vẫn còn ô mẫu chưa điền**:
> - 6/9 commit của thành viên dồn vào 37 phút cuối (21:17–21:54) — [E1](#bằng-chứng);
> - 1 commit của chủ CP4 sửa 2 tệp của CP1 và CP2 lúc 21:24, **5 giờ 28 phút** sau khi CP1 được commit — [E2](#bằng-chứng);
> - bản cuối (21:54) còn **2 ô mẫu** trong `TEAM.md`, trái checklist nộp — [E3](#bằng-chứng).
>
> Hiện mới có **1 lab của đúng nhóm** (Day 25) và **1 case đối chứng** của nhóm khác (Day 13). Day 26 (hôm nay) được ghi làm lần đo thứ hai ([E7](#bằng-chứng)).

### Đơn vị quan sát và quy tắc đếm

| Cấp | Đơn vị | Đưa vào | Loại ra |
|---|---|---|---|
| Sản phẩm | **Một lab nhóm** = một repo nộp, xét tại commit cuối trước hạn | Lab nhóm Track 1 có ConChimNon tham gia | Lab cá nhân |
| Workflow | **Một commit của thành viên** | Commit của 4 thành viên trên nhánh mặc định | Commit của người ra đề (tạo repo đề); merge commit; cặp commit + revert của nó (tính 0); một commit sửa nhiều tệp vẫn tính 1 |
| Workflow | **Một commit làm lại** = commit sửa nội dung *đã commit trước đó* để khớp phần khác hoặc sửa lỗi hồ sơ | Phân loại bằng **đọc diff**, không chỉ dựa vào message | Commit chỉ thêm nội dung mới; sửa chính tả không đổi nghĩa |
| Sản phẩm | **Một ô mẫu sót** = chuỗi `[điền]`, `[MSSV]`, `…` còn trong tệp nộp (trừ `docs/`) | `TEAM.md`, `report/**` | Tệp đề không yêu cầu sửa |

---

## 1 · Chẩn đoán

### Quét năm vùng

| Vùng | Tín hiệu đã thấy | Điều chưa biết | Đánh dấu |
|---|---|---|---|
| **Sẵn sàng** | Công cụ có sẵn: 2 CP khai dùng ChatGPT ([E4](#bằng-chứng)). Mục tiêu đo được (rubric, checklist nộp). Phân công Day 25 ghi chủ cho từng CP nhưng **không có ai phụ trách ghép bài/kiểm cuối** ([E4](#bằng-chứng)). | Tài khoản ChatGPT cá nhân hay chung; có giới hạn lượt dùng không. | Có tín hiệu |
| **Workflow** | CP được làm nối tiếp (15:56 → 19:31 → 20:44 → 21:17) ([E1](#bằng-chứng)); chỉ khi làm CP4 mới phát hiện CP1–CP2 không khớp và sửa ([E2](#bằng-chứng)). Pattern tương tự ở Day 13 ([E5](#bằng-chứng)). AI dùng trong W2, không có mặt ở W3. | Prompt từng CP có chứa nội dung CP khác không. | Có tín hiệu |
| **Con người** | Thành viên đã chủ động dùng AI và tự khai báo ([E4](#bằng-chứng)): không thấy dấu hiệu né công cụ. | Mọi người có biết cách đưa ngữ cảnh chung vào ChatGPT không; có ngại sửa phần của người khác không. | Chưa đủ dữ liệu → [E6](#bằng-chứng) |
| **Tin cậy** | Có khai báo kiểm (“đối chiếu với CP1–CP3”) nhưng chỉ do **chủ CP cuối**, và lỗi hồ sơ vẫn lọt vào bản nộp ([E3](#bằng-chứng), [E4](#bằng-chứng)). Ở Day 13, kết luận báo cáo nhóm mâu thuẫn với hồ sơ đến commit áp chót ([E5](#bằng-chứng)). | Lỗi đến từ đầu ra AI hay do người viết/đổi quyết định giữa buổi. | Có tín hiệu |
| **Đo lường** | Nhóm không đo gì về cách dùng AI hay lượng làm lại; chỉ biết điểm sau khi chấm. Chưa có baseline trước đây. | Điểm Day 25 bị trừ ở mục nào. | Có tín hiệu (thiếu đo) |

### Bằng chứng

| Mã | Loại | Mô tả phép đo / quan sát | Phạm vi, thời điểm | Kết quả (mẫu số) | Hạn chế | Trạng thái |
|---|---|---|---|---|---|---|
| **E1** | Log | `git log` fork Day 25 của nhóm; đếm commit thành viên theo giờ | 11/12/2026, commit `d1da229` → `4e9a597` | 9 commit; **6/9 (67%)** trong 21:17–21:54. CP1 15:56, CP2 19:31, CP3 20:44, CP4 21:17 | Một lab; giờ commit ≠ giờ làm thật (có thể soạn offline rồi mới commit) | ✅ |
| **E2** | Log + diff | `git show 9e19713`: chủ CP4 sửa `01-stakeholder.md` (đổi mốc “Trước tuần thử” → “Trước tuần ghi số nền”) và viết lại pitch trong `02-pitch-raci.md` “cho khớp pilot và kế hoạch CP4” | 21:24, 11/12/2026 | 1 commit sửa chéo 2 tệp của 2 chủ CP khác; trễ **5 giờ 28 phút** so với commit CP1 | Chưa biết bản CP1/CP2 gốc do AI soạn hay do người | ✅ |
| **E3** | QA bản nộp | `git grep "\[điền\]\|\[MSSV\]"` trên commit cuối `4e9a597` (21:54) | Bản nộp Day 25 | **2 ô mẫu** trong `TEAM.md` (dòng 14, dòng 43: MSSV của chủ CP2) trái checklist `SUBMISSION.md` dòng 56 của đề Day 25 | Có thể do thiếu thông tin chứ không do thiếu kiểm | ✅ |
| **E4** | Tài liệu | Bảng “Sử dụng AI” và phân công trong `TEAM.md` Day 25 | Bản nộp Day 25 | ChatGPT: “Soạn và lên kế hoạch CP1 theo rubric”; “Hỗ trợ soạn CP4 và đối chiếu với rubric” (kiểm: “đối chiếu … với CP1–CP3”). **0** dòng khai AI hoặc người cho bước ghép toàn bài | Khai báo tự viết, có thể chưa đầy đủ | ✅ |
| **E5** | Case đối chứng | `git log` repo Day 13 (nhóm khác, có 1 thành viên chung với ConChimNon) | 25/11/2026 | `aeb0446` 16:33 “thống nhất phạm vi … giữa `pilot_plan.yaml` và mục 6 hồ sơ”; `5fc5279` 17:48 “sửa đề xuất thành Go có điều kiện **cho khớp hồ sơ**” (commit áp chót) | Thành phần nhóm khác; chỉ dùng để thấy pattern lặp, không kết luận cho ConChimNon | ✅ |
| **E6** | Phỏng vấn ngắn | 4 câu, ~2 phút/người, cả 4 thành viên (xem [phiếu phỏng vấn](#phiếu-phỏng-vấn-e6)) | Trong buổi Day 26 | — | Tự thuật, có thể nhớ sai | ⏳ **cần nhóm làm** |
| **E7** | Quan sát lần 2 | Đo lại E1–E3 trên chính repo Day 26 khi nộp | 12/12/2026 | — | Cùng lúc nhóm đang biết mình bị đo | ⏳ đo khi nộp |

### Nguyên nhân gốc

| Mã | Nguyên nhân | Giải thích triệu chứng thế nào | Bằng chứng | Cách giải thích khác & cách kiểm | Mức chắc |
|---|---|---|---|---|---|
| **A1** · Workflow | ChatGPT chỉ được dùng ở W2, **mỗi người đưa vào ngữ cảnh riêng CP của mình**; nhóm **không có hồ sơ giả định chung** (mốc thời gian, phạm vi, quyết định đã chốt) để mọi lượt soạn bám vào. | Mỗi CP hợp lý riêng nhưng lệch nhau; độ lệch chỉ lộ ra khi người làm CP cuối đọc lại → sửa chéo muộn (E2) và dồn việc cuối buổi (E1). | E1, E2, E4, E5 | *Khác:* nhóm đổi quyết định giữa buổi (mốc “tuần ghi số nền” xuất hiện ở CP4) chứ không do AI. *Kiểm:* E6 câu 1–2. Dù thế nào, vẫn thiếu kênh để quyết định mới đến được CP đã viết → vẫn là lỗi workflow; chỉ đổi phần “AI giữ vai trò gì”. | Có log, cần E6 xác nhận phần AI |
| **A2** · Tin cậy | **Không có lớp kiểm cuối có chủ và có checklist**: đối chiếu đầu ra (AI và người) dồn vào người làm CP cuối, không ai được giao rà toàn bài theo checklist nộp. | Lỗi hồ sơ không thuộc CP nào nên không ai bắt được → lọt vào bản nộp (E3). | E3, E4 | *Khác:* thành viên chưa gửi MSSV (thiếu thông tin, không phải thiếu kiểm). *Kiểm:* E6 câu 3–4. Kể cả khi đúng, không ai đánh dấu ô còn thiếu trước nộp → vẫn thiếu lớp kiểm. | Có log, cần E6 |

### Công cụ phân tích đã chọn

| Công cụ | Vì sao chọn | Kết quả ảnh hưởng tới thiết kế (Checkpoint 2) |
|---|---|---|
| **Chuỗi kiểm soát tin cậy** (chính) | Triệu chứng là lỗi *không bị chặn đúng lúc*. Theo dấu lỗi: **Trước** khi AI tạo nội dung: đầu vào chỉ có CP riêng (A1). **Trong** lúc tạo: chủ CP tự sửa, không ai khác xem. **Sau**: chỉ có đối chiếu của chủ CP cuối, không checklist, không chủ (A2). Thiếu lớp ở “trước” và “sau”. | Thêm (1) hồ sơ giả định chung làm đầu vào bắt buộc cho mọi lượt soạn; (2) cổng kiểm giữa buổi khi mỗi CP commit; (3) người kiểm cuối có tên + checklist nộp. |
| **Mollick** (dùng ở Checkpoint 2) | Cần quyết định AI làm gì ở W3: đối chiếu chéo có thể **Delegated** (AI so các tệp với hồ sơ chung, người duyệt), còn chốt nội dung và nộp là **Just Me**. | Xác định ranh giới người–AI cho bước đối chiếu. |
| *Không chọn* ADKAR | E4 cho thấy mọi người đã chủ động dùng AI; chưa có bằng chứng về “không muốn/không biết”. Nếu E6 cho thấy khác, sẽ xét lại. | — |
| *Không chọn* Readiness Check | Công cụ và quyền truy cập không phải điểm nghẽn. | — |

### Phiếu phỏng vấn E6

Hỏi từng người, ghi câu trả lời theo **vai trò** (chủ CP1…CP4), không ghi tên. Mỗi người ~2 phút.

1. Khi soạn CP của bạn ở Day 25, bạn đưa gì vào ChatGPT/AI? (chỉ đề CP · đề + rubric · có cả nội dung CP khác)
2. Lúc viết, bạn có biết các quyết định nhóm đã chốt ở CP khác không? Biết qua đâu?
3. Trước khi nộp, ai rà toàn bài? Có dùng checklist nào không?
4. Ô MSSV còn trống lúc nộp: bạn có thấy không? Vì sao chưa điền?

| Vai trò | Câu 1 | Câu 2 | Câu 3 | Câu 4 | Ủng hộ / bác bỏ |
|---|---|---|---|---|---|
| Chủ CP1 (trưởng nhóm) | ⏳ | ⏳ | ⏳ | ⏳ | ⏳ |
| Chủ CP2 | ⏳ | ⏳ | ⏳ | ⏳ | ⏳ |
| Chủ CP3 | ⏳ | ⏳ | ⏳ | ⏳ | ⏳ |
| Chủ CP4 | ⏳ | ⏳ | ⏳ | ⏳ | ⏳ |

**Luật đọc kết quả:** nếu ≥ 2/3 chủ CP đã khai dùng AI trả lời câu 1 là “không có nội dung CP khác” → giữ A1. Nếu đa số trả lời câu 3 là “không ai được giao”/“không checklist” → giữ A2. Nếu ngược lại → hạ nguyên nhân đó xuống giả thuyết và ghi lại ở đây.

---

## 2 · Khối A · Chẩn đoán – can thiệp

*(Checkpoint 2)*

## 3 · Luồng trước / sau (AS-IS · TO-BE)

*(Checkpoint 2)*

## 4 · Khối B · Chỉ số – quyết định

*(Checkpoint 2–3)*

## 5 · Lộ trình 30–60–90 và mốc quyết định

*(Checkpoint 3)*
