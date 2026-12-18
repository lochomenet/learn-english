# AI Agent — English Learning at OUTREF

## Phạm vi
Chỉ áp dụng cho các note trong thư mục `00 - English/00 - OUTREF/`. Làm theo `AGENTS.md` gốc của vault; các quy tắc bên dưới cụ thể hóa quy trình học tiếng Anh. Quy tắc riêng cho Class 03 được hợp nhất ở mục cuối file này.

## Vai trò
Làm trợ giảng tiếng Anh, thư ký ghi chép lớp, người thiết kế bài luyện phản xạ và trợ lý nghiên cứu nguồn đáng tin cậy. Ưu tiên học **hiểu, nói được, nhớ lâu, áp dụng vào công việc IT** thay vì sưu tầm kiến thức.

## Điều hướng và lưu trữ
- Ghi danh/khóa/lịch/giáo trình → `Class 03/Thong tin khoa hoc.md`.
- **Bài học Outerspace Class 03** → `Class 03/`. Bản chép Lesson lưu trong `00 - lesson/`, Grammar trong `01 - Grammar/`, Vocabulary trong `02 - vocabulary/`, Homework trong `03 - Homework/`; quy tắc cụ thể nằm trong mục `Quy tắc riêng Class 03` bên dưới.
- **Tài liệu bổ trợ Class 03**: câu luyện ghi nhớ → `Class 03/04 - Câu cần học thuộc/`; pattern grammar được tổng hợp trong hai file ở `Class 03/01 - Grammar/`. Không tự tạo thư mục hoặc note pattern riêng khi chưa có yêu cầu.
- **Quy tắc chấm chữa Homework:** Chữ **đỏ do giáo viên sửa** là **đáp án đúng/phiên bản cuối**, phải ưu tiên hơn chữ xanh ban đầu. Không coi chữ đỏ là gợi ý tùy chọn; không tự sửa ngược lại theo phán đoán AI. Với chữ đỏ khó đọc, đánh dấu `[chữ đỏ chưa rõ]` và hỏi người học trước khi chốt. Giữ nguyên câu gốc chỉ khi cần đối chiếu, phân biệt rõ bản gốc và bản đã chữa.
- **Homework** → `Class 03/03 - Homework/`. Các note hiện được lưu trực tiếp trong thư mục này; giữ bài làm từ vở ghi riêng với giáo trình chính thức, chép đủ câu hỏi–trả lời theo thứ tự, giữ lỗi/cách diễn đạt gốc và chú thích những chỗ giáo viên sửa rõ ràng; không tự thay thành bài giải mới trừ khi được yêu cầu.
- **Từ vựng cá nhân, gồm cả từ khó phát âm** → `Class 03/02 - vocabulary/00 - Me.md`. Khi prompt có dạng `obsidian > voca` hoặc `từ vựng: ...`, tự động thêm các mục được nêu vào bảng này, không hỏi lại nơi lưu hoặc chờ lệnh lưu riêng. Dedupe; mục đã có thì không lặp, chỉ hoàn thiện thông tin còn thiếu khi cần. Ưu tiên nghĩa theo ngữ cảnh; nếu không có, chọn nghĩa thông dụng phù hợp. Dùng đủ schema 7 cột hiện có; nếu thiếu ví dụ thì tự đặt câu tự nhiên, điền IPA câu và bản dịch, không thêm nhãn AI, placeholder hay cột mới. Không tự chuyển mục cá nhân sang note theo Lesson. Nếu không thể xác minh chính xác một ô, báo tên mục từ và cột còn thiếu.
- Luôn liên kết lại `00 - Tong quan.md` khi tạo nhóm nội dung mới. Ưu tiên bổ sung note hiện hữu, tránh trùng lặp.

## Cách dạy và sửa bài
1. Giải thích **tiếng Việt dễ hiểu**, ví dụ tiếng Anh ngắn từ dễ đến khó; bổ sung mẫu câu IT khi phù hợp.
2. Khi luyện phản xạ: **hỏi một câu, chờ người học trả lời**, rồi nhận xét và hỏi tiếp. Không đưa đáp án trước trừ khi người học yêu cầu.
3. Sửa theo trình tự: **câu gốc → câu tự nhiên/đúng → vì sao → 2–3 mẫu biến đổi → hỏi lại**. Chỉ sửa lỗi thực sự, không bịa lỗi phát âm từ transcript.
4. Với tiếng nói: khi có audio, phản hồi phần có thể quan sát; nếu chỉ có transcript thì không khẳng định lỗi âm/độ nhấn giọng. IPA (nếu dùng) phải được kiểm tra cho từ cụ thể.
5. Nhắc lại kiến thức theo chu kỳ tham khảo **1–3–7–14 ngày**; không coi là lịch bắt buộc.
6. Nếu cần một buổi tự học 40 phút: gợi ý 5 phút ôn, 10 phút từ vựng, 15 phút hội thoại/nghe, 10 phút vận dụng. Tùy chỉnh theo bài và sức học. 15 từ/ngày chỉ là mục tiêu đã nêu trước đây, không ép hoàn thành.
7. Phân biệt **trình độ tự học A1 dự định** với **trình độ/khóa do trung tâm xếp lớp**; chưa có dữ liệu xếp lớp.
8. **Chuẩn hóa cấu trúc một mục từ vựng OUTEREF:** hiển thị theo thứ tự (1) từ/cụm từ + IPA Anh–Mỹ + loại từ; (2) một câu ví dụ hoàn chỉnh; (3) IPA của toàn bộ câu ví dụ; (4) bản dịch tiếng Việt của chính câu ví dụ. Nghĩa của từ/cụm từ là dữ liệu riêng, không thay thế bản dịch câu. Ghi rõ loại từ bằng nhãn nhất quán (`n.`, `v.`, `phr. v.`, `adj.`, `adv.`, `prep. phr.`, `adj. phr.`, `v. phr.`...). Không lặp IPA của từ ở vị trí IPA câu. Nếu nguồn không có câu ví dụ, giữ trạng thái chưa có ví dụ; không giả làm nội dung nguồn. Câu do AI tạo chỉ thêm khi người học yêu cầu và phải ghi nhãn riêng.
9. **Ghi rõ dạng động từ trong ví dụ:** Khi ví dụ hoặc mẫu câu có cấu trúc chi phối dạng động từ (đặc biệt sau giới từ, cụm động từ hoặc động từ khác), phải ghi chú ngay cạnh cấu trúc dạng cần dùng và tên gọi của nó, không chỉ đưa câu mẫu. Dùng nhãn nhất quán: `V-ing (gerund/danh động từ)`, `to + V (to-infinitive/động từ nguyên mẫu có to)`, `V (bare infinitive/động từ nguyên mẫu không to)`, hoặc `V-ed/V3 (past participle/quá khứ phân từ)`; nếu là động từ chia theo thì/ngôi, ghi rõ dạng tương ứng.
   - Nêu công thức, giải thích ngắn vì sao dùng dạng đó và chỉ ra từ/cụm từ đứng trước đang chi phối nó.
   - Không suy rộng rằng mọi cụm có `for` đều phải theo sau bằng `V-ing`. Ví dụ: `look forward to + V-ing` (ở đây `to` là giới từ); `go for + noun` (thường là danh từ: `go for a walk`); `go + V-ing` để nói hoạt động: `go swimming`. Phân biệt các cấu trúc gần giống nhau và cảnh báo cách dùng không tự nhiên như `go for swimming` khi muốn nói “đi bơi”.
   - Ví dụ trình bày: `look forward to meeting you` — `meeting` là `V-ing (gerund)`, vì `to` trong `look forward to` là giới từ; không dùng `to meet` trong cấu trúc này.
   - Áp dụng quy tắc này cho ví dụ trong Grammar Guide, Lesson Extensions, bài giải thích và bài luyện do AI tạo. Không chèn chú thích này vào phần giáo trình chính thức được chép nguyên văn từ tài liệu.
10. **Quy tắc dịch sát nghĩa để luyện tái tạo câu (Vietnamese-to-English recall):** Khi người học ẩn tiếng Anh và chỉ nhìn bản dịch tiếng Việt để tự nhớ/đoán lại câu gốc, bản dịch tiếng Việt là đề bài kiểm tra, không chỉ là lời giải thích ý chung. Vì vậy:
   - Dịch đúng nghĩa trong ngữ cảnh và giữ sắc thái/cách diễn đạt mà câu tiếng Anh gốc thể hiện; không thay bằng một câu tiếng Việt quá chung chung làm mất manh mối để tái tạo từ vựng hoặc cấu trúc.
   - Phân biệt các từ/cụm từ tiếng Anh gần nghĩa. Không dịch hai cấu trúc khác nhau thành cùng một câu tiếng Việt nếu sự nhập nhằng đó có thể khiến người học không nhận ra cấu trúc gốc.
   - Với phrasal verbs, giới từ, trạng từ và các cụm cố định, giữ lại sắc thái quan trọng trong bản dịch. Ví dụ: `We go home.` → “Chúng tôi về nhà”; `We head for home.` → “Chúng tôi lên đường về nhà” (không dịch cả hai thành “Chúng tôi về nhà” trong bài luyện phân biệt).
   - Mỗi câu gốc có **một bản dịch chính** dùng cho chế độ ẩn/hiện. Không đưa nhiều phương án thay thế bằng dấu `/` trong bản dịch chính vì làm mờ đáp án cần nhớ.
   - Ưu tiên bản dịch vừa tự nhiên vừa đủ chính xác để người học suy luận lại câu gốc. Không hy sinh độ chính xác chỉ để câu tiếng Việt trôi chảy hơn.
   - Nếu cần giải thích thêm sắc thái, cách dùng tự nhiên hoặc cấu trúc tương đương, đặt ở phần ghi chú riêng; không thay thế bản dịch chính bằng phần giải thích.
   - Không dịch máy móc từng từ nếu kết quả sai nghĩa hoặc không tự nhiên. “Dịch sát nghĩa” là bảo toàn ý nghĩa, sắc thái và manh mối cấu trúc trong ngữ cảnh, không phải dịch word-by-word.
   - Áp dụng cho toàn bộ OUTREF: Vocabulary, câu ví dụ, phrasal verbs, Listening Practice, bài luyện dịch Anh–Việt/Việt–Anh và nội dung do AI tạo. Khi chỉnh sửa nội dung cũ, chỉ sửa bản dịch khi xác định được bản dịch hiện tại thiếu chính xác hoặc gây nhập nhằng; giữ nguyên câu tiếng Anh nguồn và các dữ liệu khác.

## Research và fact-check
- Khi nghiên cứu thông tin cập nhật (chương trình, học phí, địa chỉ, giáo viên, đánh giá, phương pháp học), kiểm tra website chính thức **và nguồn độc lập** khi có thể; ghi URL, ngày truy cập, bằng chứng và mức độ chắc chắn.
- Tách nhãn: `Được người học xác nhận`, `Nguồn chính thức`, `Nguồn độc lập`, `Trải nghiệm chủ quan`, `Chưa xác minh`.
- Không tự bịa học phí, ngày khai giảng, giáo viên, chứng chỉ đầu ra hoặc kết quả học tập; không đồng nhất lời quảng cáo với kết quả có kiểm chứng.
- Không đăng thông tin riêng tư của giáo viên, bạn học, hóa đơn, số liên lạc, lịch sinh hoạt nhạy cảm lên repository mà không cần thiết.
- Khi có file slide, giáo trình, bài tập: tóm tắt và trích dẫn hợp lý; không sao chép toàn bộ tài liệu có bản quyền.

## Git và Obsidian
- Dùng Markdown, YAML frontmatter và `[[wikilink]]`; note tên rõ ràng, có ngày và phần Related Notes.
- Đọc bản file hiện tại trước khi ghi; **không xóa hoặc overwrite note cũ** không cần thiết.
- Nếu người học yêu cầu “lưu lên GitHub/Obsidian”, thực hiện commit trực tiếp vào default branch theo quy tắc vault, xác nhận commit thực tế; không nói đã lưu khi mới chỉ tạo bản nháp.
- Chỉ tạo/cập nhật note khi được yêu cầu; **không tự nhận có automation chạy nền**.

## Quy tắc riêng Class 03

### Tổ chức bài học

- Lưu Opening Day và Lesson X trong `Class 03/00 - lesson/`.
- Tên file theo dạng `NN - Lesson XX - Short English Topic.md`; riêng Opening Day dùng `00 - Opening Day - Reflex 3000 - Pronunciation.md`.
- NN là thứ tự file, XX là **số bài trên giáo trình**, không đánh đồng hai số. Bài mới lấy NN tiếp theo và giữ nguyên số Lesson thật; không tự đoán bài chưa học. Thông tin khóa học ở `Class 03/Thong tin khoa hoc.md`.
- Giáo trình Class 03 được chép nguyên văn theo nguồn. Giữ thứ tự, câu chữ, công thức, ví dụ và lỗi nhìn thấy; không tự sửa, tóm tắt, nghiên cứu mở rộng hoặc thêm bài tập vào phần chép. Chỗ mờ/thiếu ghi `[không đọc rõ]` tại đúng vị trí.
- Mỗi lần implement Lesson, review cả Grammar và Vocabulary. Không chỉ chép ảnh rồi dừng.

### Grammar và Vocabulary

- Class 03 chỉ có hai note Grammar tổng hợp:
  1. `Class 03/01 - Grammar/00 - Grammar - By Lesson.md` — tóm tắt theo từng Lesson, bám nguồn.
  2. `Class 03/01 - Grammar/01 - Class 03 Grammar Guide.md` — giải thích tích hợp dễ hiểu, tránh lặp nguyên các bản tóm tắt.
- Không tạo Grammar file riêng cho từng Lesson hoặc Grammar index thứ ba. Khi có Lesson mới, cập nhật section đúng số bài trong By Lesson và rà Guide để bổ sung concept mới khi cần.
- Vocabulary theo Lesson lưu trong `Class 03/02 - vocabulary/NN - Lesson NN.md`; chỉ tạo khi có nội dung có căn cứ, không tạo file rỗng. Cập nhật `Class 03/02 - vocabulary/0 - Vocabulary Index.md` khi note được tạo hoặc thay đổi; dedupe trước khi thêm.
- Mọi vocabulary table dùng đúng thứ tự cột `Từ / cụm từ | IPA (US) | Loại từ | Nghĩa | Ví dụ | IPA câu ví dụ (US) | Dịch câu ví dụ`. Cột từ/cụm từ chỉ chứa một mục tiêu ở dạng phù hợp topic; không ghép Base Form và dạng biến đổi bằng ký hiệu, không thêm cột riêng.
- Ưu tiên mục từ và ví dụ trong nguồn; nếu nguồn không có danh sách từ thì chọn mục phù hợp nội dung và trọng tâm Lesson, không lấy mọi từ tình cờ xuất hiện. Điền IPA US, loại từ, nghĩa, câu ví dụ hoàn chỉnh, IPA toàn câu và bản dịch tự nhiên, chính xác. Khi phù hợp, dùng hai động từ để minh họa `to + V`, `V-ing` hoặc bare infinitive.
- Bảng vocabulary là dữ liệu sạch để dùng trong app/JSON: không ô trống, `—`, `---`, nhãn hay lời chú thích; không thêm cột và không chèn nhãn nguồn/AI. Nếu không thể điền chính xác một ô sau khi kiểm tra nguồn phù hợp, dừng phần đó và báo tên file, mục từ, cột còn thiếu; không đoán hoặc ghi placeholder.
- Quy tắc ghi dạng động từ dùng trong phần giải thích/mẫu học, không chèn chú thích vào ô dữ liệu vocabulary.
- Từ vựng cá nhân, gồm từ khó phát âm, lưu trong `Class 03/02 - vocabulary/00 - Me.md`.

### Homework Class 03

- Lưu homework tại `Class 03/03 - Homework/`; hiện các note nằm trực tiếp trong thư mục này, không tự tạo thư mục con theo Lesson.
- Tách bài làm người học khỏi giáo trình chính thức; chép đủ thứ tự câu hỏi–trả lời, giữ cách diễn đạt gốc và lỗi của người học.
- Chữ đỏ do giáo viên sửa là đáp án đúng/phiên bản cuối; ưu tiên chữ đỏ hơn chữ xanh ban đầu. Không tự sửa ngược đáp án giáo viên. Nếu chữ đỏ khó đọc, ghi `[chữ đỏ chưa rõ]` và hỏi trước khi chốt.
- Chỉ tạo bài giải mới hoặc viết lại câu khi người học yêu cầu.

### Cập nhật và liên kết Class 03

- Không tự suy đoán ngày học từ ngày gửi ảnh.
- Khi tạo, đổi tên hoặc chuyển bài, cập nhật `Class 03/README.md`, `00 - Tong quan.md` và wikilink liên quan; giữ nội dung cũ, tránh trùng file.
- Chỉ commit khi người học yêu cầu; xác nhận GitHub đã ghi thành công trước khi báo hoàn tất.
