# Lời đọc thuyết trình: YouTube Script Harness

Trên slide chỉ để ý chính, đây là lời đọc đầy đủ (trong deck bấm **N**). Người nói là **gợi ý** theo phân hệ mỗi người sở hữu, nhóm tự đổi lại cho phù hợp.

## 01. YouTube Script Harness

**Gợi ý người nói:** Ngô Hoàng Trường Đạt

Xin chào thầy cô và các bạn. Nhóm em gồm 5 thành viên, trưởng nhóm là Ngô Hoàng Trường Đạt. Hôm nay nhóm trình bày YouTube Script Harness: một hệ thống AI Agent chạy ngay trên máy của creator, biến ý tưởng thành kịch bản video giáo dục tiếng Việt, mà câu nào cũng truy được về nguồn. Toàn bộ dự án gói trong một câu: AI viết, Code kiểm, Creator chốt. Dải phía dưới là toàn bộ hành trình: creator đưa ý tưởng và góc nhìn riêng, DeepSeek viết, lớp Harness bằng TypeScript kiểm từng câu, creator duyệt, và cuối cùng hệ thống xuất ra bộ kịch bản kèm video MP4 có phụ đề. Bốn con số bên dưới là nền móng kỹ thuật mà các phần sau sẽ lần lượt giải thích: 12 trạng thái, 15 bất biến, 223 bài test và 18 trên 18 tiêu chí nghiệm thu.

## 02. Đội ngũ 5 thành viên

**Gợi ý người nói:** Ngô Hoàng Trường Đạt

Nhóm em có 5 thành viên. Em là Ngô Hoàng Trường Đạt, trưởng nhóm, phụ trách lõi điều phối. Bạn Nguyễn Duy Phong phụ trách tìm và xử lý nguồn. Bạn Nguyễn Quang Nhật Nam phụ trách phần AI và sinh ảnh. Bạn Võ Trung Thành phụ trách kiểm chứng bằng chứng. Bạn Dương Quốc Thái phụ trách CLI, xuất file và kiểm thử.

## 03. Bài toán: 1 prompt, 5 lỗi chết người

**Gợi ý người nói:** Nguyễn Duy Phong

Bên trái là chuyện thường gặp: creator gõ một prompt vào ChatGPT và nhận về một kịch bản trông rất ổn. Nhưng nhìn kỹ có 5 chỗ sai, em đánh số đỏ. Một: tiêu đề có con số 92 phần trăm người xem hiểu sai. Con số này AI tự bịa để câu view, không có nguồn nào. Hai: AI ghi theo NASA và theo trang tin X, nghe như 2 nguồn, nhưng trang X chỉ đăng lại bài NASA, thực chất chỉ là 1 nguồn. Ba: câu mở đầu xin chào các bạn, hôm nay chúng ta cùng khám phá là giọng chung chung, mất chất riêng của kênh. Bốn: đoạn giải thích tán xạ trùng nguyên văn với một tập cũ của chính kênh. Năm, nguy hiểm nhất: phần mô tả YouTube làm lộ tên một file ghi chú nội bộ. Viết nhanh được một phút nhưng phải soát hàng giờ, và chỉ cần sót một lỗi là kênh giáo dục mất uy tín.

## 04. Giải pháp: nhốt AI trong khung luật

**Gợi ý người nói:** Ngô Hoàng Trường Đạt

Giải pháp của nhóm là kiến trúc Agent Harness, tạm dịch là bộ yên cương cho AI. Ở giữa hình là mô hình ngôn ngữ, phần sáng tạo. Bao quanh nó là một vòng luật viết bằng TypeScript và Zod. Mọi thứ AI sinh ra muốn đi ra ngoài đều phải qua 4 lớp chặn: kiểm schema, kiểm câu trích dẫn có thật trong nguồn, đếm nguồn theo gốc xuất xứ, và lớp duyệt của creator, gồm hai lần duyệt là duyệt dàn ý và duyệt cuối. Cột trái là những việc AI làm giỏi: hỏi góc nhìn, lập dàn ý, viết lời thoại, đọc hiểu nguồn, vẽ storyboard. Cột phải là những việc AI tuyệt đối không được quyết: chuyển trạng thái, đếm nguồn, chặn xuất bản, khóa ngân sách, ẩn nguồn nội bộ. Các việc này do code quyết 100 phần trăm, chạy tất định, lần nào cũng ra cùng một kết quả. Tóm lại: AI đề xuất, Code phán quyết, Creator chốt.

## 05. 5 vai DeepSeek, harness điều phối

**Gợi ý người nói:** Nguyễn Quang Nhật Nam

DeepSeek được chia thành năm vai, nối thành một dây chuyền, cộng hai công cụ không phải LLM. Ô Brief gồm hai vai: chat brief trò chuyện lấy yêu cầu với nhiệt độ 0.4, ask brief hỏi lại góc nhìn với nhiệt độ 0.2. Thiếu góc nhìn creator thì hệ thống dừng chờ, chưa đi tiếp. Công cụ Search dùng Tavily, tìm tối đa 3 truy vấn công khai và 8 nguồn. Outline lập dàn ý ở nhiệt độ 0.3. Creator duyệt dàn ý ở cổng một thì Writer mới được chạy. Writer viết lời thoại và gợi ý hình cho từng cảnh ở nhiệt độ 0.45, mỗi cảnh là một task có checkpoint, hỏng thì thử lại tối đa 4 lần. Verifier chạy ở nhiệt độ 0.0 để kết quả lặp lại được: tách phát biểu, chấm verdict, trích dẫn phải khớp nguyên văn. Công cụ ảnh Gemini hoặc 9Router vẽ storyboard từ gợi ý hình, chạy riêng, không tính vào ngân sách. Cuối cùng creator duyệt ở cổng hai thì mới được export 4 file. Sau đó, nếu muốn, có thể render thêm video MP4. Dải dưới cùng là harness viết bằng TypeScript và Zod: kiểm schema mọi output, ghi sổ 12 lượt gọi model trước khi gửi, lưu checkpoint để resume không gọi lại, và không để nguồn nội bộ lộ ra ngoài.

## 06. Máy trạng thái 12 bước, 2 cổng duyệt creator

**Gợi ý người nói:** Ngô Hoàng Trường Đạt

Đây là trái tim của hệ thống: máy trạng thái 12 bước trong src/contracts. Mỗi bước chỉ được đi tới các bước có trong bảng ALLOWED_TRANSITIONS, không có chuyện nhảy cóc. Đường màu xanh là luồng bình thường. Ba ô viền vàng có ổ khóa là ba lần hệ thống dừng chờ creator. Ô đầu không phải cổng duyệt mà là chờ bổ sung: chưa có góc nhìn creator thì dừng ở AWAITING_BRIEF_ANGLE. Hai ô còn lại là hai cổng duyệt bắt buộc. Cổng một: chưa duyệt đúng phiên bản dàn ý thì Writer không được chạy. Cổng hai: duyệt cuối, mọi cảnh báo còn mở phải có quyết định kèm lý do. Ô DRAFT_READY_FOR_VERIFICATION là checkpoint: viết xong là lưu ngay, nếu app sập thì lệnh resume chạy thẳng Verifier, không tốn thêm một lượt Writer. Ô NEEDS_REPAIR viền đỏ là điểm dừng an toàn. Từ đây hệ thống không bao giờ tự gọi model, creator phải chủ động revise hoặc recheck. Thầy cô có thể bấm vào bất kỳ ô nào để xem nó được phép đi tiếp tới đâu.

## 07. Chấm bằng chứng tất định

**Gợi ý người nói:** Võ Trung Thành

Slide này cho thấy hệ thống chấm một phát biểu như thế nào. Lấy phát biểu: ánh sáng xanh bị tán xạ mạnh hơn ánh sáng đỏ. Verifier tìm được 4 đoạn nguồn. Bước một, lọc: chỉ đoạn có verdict là supports mới được đếm. Đoạn từ blog ảnh bị đánh unrelated nên bị loại. Partial hay conflicts cũng không được đếm. Bước hai, gộp theo gốc xuất xứ originId: bài gốc NASA và bản đăng lại trên trang mirror có cùng originId, nên chỉ tính là 1. Cộng thêm NOAA là 2 nguồn độc lập, phát biểu đạt mức 2+ nguồn. Hàng dưới là ba cơ chế đi kèm. Câu trích dẫn phải khớp với văn bản gốc sau khi chuẩn hóa tiếng Việt NFC, vì cùng một chữ có dấu có thể được mã hóa theo hai cách khác nhau. Chống lặp: hệ thống so từng cụm 5 từ với kịch bản cũ, độ trùng Jaccard từ 0.60 trở lên là gắn cờ. Cuối cùng có 6 loại cảnh báo biên tập, loại nào cũng phải có quyết định kèm lý do của creator thì mới được duyệt cuối.

## 08. Bảo mật nhiều lớp như củ hành

**Gợi ý người nói:** Nguyễn Duy Phong

Bảo mật được thiết kế như một củ hành. Ở lõi là tài liệu nội bộ của creator, gắn nhãn visibility internal. Lớp thứ nhất: câu truy vấn gửi lên Tavily chỉ dùng chủ đề, câu hỏi nghiên cứu và từ khóa, không bao giờ chứa nội dung file nội bộ. Lớp thứ hai: file youtube-metadata.md chỉ liệt kê nguồn công khai, nguồn nội bộ chỉ nằm trong evidence.md để creator tự đối chiếu. Lớp thứ ba: mọi văn bản lấy từ web được bọc trong thẻ UNTRUSTED_SOURCE_PASSAGES, và prompt hệ thống cấm model làm theo bất kỳ lệnh nào nằm trong đó. Đây là cách chống prompt injection. Lớp ngoài cùng là Web Studio: chỉ lắng nghe ở 127.0.0.1, kiểm tra header Host để chống DNS rebinding, kiểm tra Origin hoặc Referer cùng máy, và bắt buộc Content-Type là JSON. URL API phải là https. Đổi địa chỉ máy chủ model thì phải nhập lại API key, để không ai lừa được app gửi key sang máy lạ. Plugin desktop còn chặn sửa file .env và các file phiên trong runs, và chạy lệnh qua execFile chứ không qua shell.

## 09. Đầu ra: 4 file cùng phiên bản, 1 lệnh ra MP4

**Gợi ý người nói:** Dương Quốc Thái + Nguyễn Quang Nhật Nam

(Thái) Khi creator đã qua đủ hai cổng duyệt và xử lý xong mọi cảnh báo, lệnh export xuất ra 4 file. script.md là kịch bản chia cảnh, có gợi ý hình và link ảnh storyboard. evidence.md là bảng bằng chứng từng phát biểu, kể cả nguồn nội bộ, để creator tự đối chiếu. youtube-metadata.md là tiêu đề, mô tả và danh sách nguồn, chỉ gồm nguồn công khai. run-report.json là báo cáo máy đọc được: lịch sử duyệt, quyết định, log tìm kiếm, ngân sách và toàn bộ sự kiện. Con dấu xanh là bất biến số 15: cả 4 file phải cùng một cặp draftVersion và reportVersion đã duyệt. Chỉ cần sửa nháp hoặc đổi nguồn là lần duyệt cuối cũ bị hủy ngay, và file luôn được ghi nguyên tử. (Nam) Phần mới nhất: từ kịch bản đã duyệt, một lệnh render-video ra thẳng video MP4. Hệ thống kiểm tra duyệt cuối, sinh hoặc lấy lại ảnh từng cảnh bằng Gemini hoặc 9Router, chuyển ảnh SVG sang PNG 1920 nhân 1080, sinh giọng đọc tiếng Việt qua 9Router, dùng FFprobe đo thời lượng, rồi FFmpeg ghép video 1080p 30 khung hình mỗi giây. Lời thoại được tách theo câu thành file phụ đề subtitles.srt, thời gian bám đúng từng cảnh. Timeline bên dưới cho thấy ba hàng ảnh, giọng đọc và phụ đề chạy song song.

## 10. 1 lõi, 3 kênh, thêm nguồn tin tuần

**Gợi ý người nói:** Dương Quốc Thái

Toàn bộ quy tắc nằm trong một lõi duy nhất, và có 3 cách dùng lõi này. Một là Web Studio chạy ở localhost cổng 3456, giao diện chat kèm Canvas, có chế độ chạy ngầm, sinh ảnh và dựng video ngay trên trình duyệt. Hai là CLI với 19 lệnh, dành cho người muốn tự động hóa. Ba là plugin cho ứng dụng DeepSeek Harness Desktop với 16 tool tên ysh, để chat với agent mà vẫn đi qua đủ các cổng duyệt. Vì cả 3 kênh gọi cùng một lõi, 15 bất biến được giữ y hệt nhau, không kênh nào đi đường tắt được. Bên trái là phần mở rộng mới: quét nguồn tin công nghệ hằng tuần. Hệ thống dùng Tavily Search kèm Tavily Extract để lấy nội dung bài, đọc GitHub Releases và GitHub Trending. Tin đã chọn được đưa vào lệnh start làm nguồn công khai, rồi vẫn phải đi qua đúng quy trình kiểm chứng như mọi nguồn khác.

## 11. Case study: Vì sao bầu trời có màu xanh?

**Gợi ý người nói:** Võ Trung Thành

Đây là kết quả chạy thật lệnh compare-baseline với chủ đề vì sao bầu trời có màu xanh. Em kéo thanh trượt ở giữa để so hai bản. Bên trái là bản v1 viết thẳng: tiêu đề có câu 92 phần trăm người xem hiểu sai về ánh sáng mặt trời. Verifier không tìm được nguồn nào, nên gắn mức no_source_found và cảnh báo W:unverified_claim:C01. Cảnh S02 trùng nguyên văn file kịch bản cũ old-light-scattering.md, điểm trùng là 1.00 trên 41 token, nên bị gắn cờ similarity_overlap. Với 2 cảnh báo đang mở, lệnh duyệt cuối bị chặn. Bên phải là bản v2 sau khi creator chạy revise draft: con số 92 phần trăm bị bỏ, S02 được viết lại theo câu chuyện riêng của creator, phát biểu chính đạt 2 nguồn độc lập là NASA và NOAA. Duyệt cuối thành công và xuất đủ 4 file. Điểm quan trọng là hệ thống chỉ ra đúng vị trí lỗi, còn quyết định sửa thế nào vẫn là của creator.

## 12. Chất lượng kỹ thuật bằng con số

**Gợi ý người nói:** Dương Quốc Thái

Về chất lượng kỹ thuật, nhóm chứng minh bằng con số. Dự án có 223 bài test tự động, được thiết kế chạy ở chế độ mock, không cần API key và không gọi mạng thật. Theo file feature_list.json, 18 trên 18 tiêu chí nghiệm thu đều đạt, gồm 14 tiêu chí chức năng, 2 tiêu chí bảo mật, 1 cho Web Studio và 1 cho plugin desktop. Theo rubric đánh giá Agent Harness, nhóm đạt 12 trên 12 điểm, tức 6 hạng mục, mỗi hạng mục 2 điểm. Dependency lúc chạy chỉ có đúng một thư viện là Zod. Code chạy thẳng TypeScript trên Node 24 với cờ erasableSyntaxOnly, không cần bước build. Mọi thay đổi trước khi gộp phải qua đủ ba cổng ở hàng dưới: typecheck, test và doctor.

## 13. Lộ trình và Demo trực tiếp

**Gợi ý người nói:** Ngô Hoàng Trường Đạt

Nhìn lại lộ trình như một tuyến metro. Bốn ga màu xanh đã hoàn thành: lõi kịch bản có kiểm chứng, Web Studio và plugin desktop, dựng video MP4 có phụ đề, và quét tin đa nguồn. Bốn ga tiếp theo là: embedding ngữ nghĩa tiếng Việt để chống lặp theo ý chứ không chỉ theo chữ, nạp thêm PDF và transcript YouTube làm nguồn, xuất timeline XML cho Premiere hoặc CapCut, và định tuyến nhiều nhà cung cấp model. Vì lõi và các adapter tách rời nhau, mỗi ga mới chỉ cần thêm adapter, 15 bất biến giữ nguyên. Bây giờ nhóm em xin chuyển sang phần demo trực tiếp. Bọn em sẽ mở Web Studio và chạy đúng ca bầu trời màu xanh vừa trình bày. Em cảm ơn thầy cô và các bạn đã lắng nghe.
