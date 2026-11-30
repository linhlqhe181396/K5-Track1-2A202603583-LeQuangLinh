# Teardown sản phẩm AI: Notion

- **Sản phẩm:** Notion
- **Họ tên:** Lê Quang Linh
- **Mã học viên:** 2A202603583
- **Vì sao chọn sản phẩm này:** Notion là không gian làm việc (tài liệu, wiki, quản lý dự án) đã có sẵn kho dữ liệu của hàng chục triệu người dùng trước khi tích hợp AI sâu vào trải nghiệm. Sản phẩm có chuỗi nước đi công khai rõ ràng từ trợ lý viết (2022), hỏi đáp trên dữ liệu nội bộ (2023), kết nối ứng dụng ngoài (2024), thay đổi cách đóng gói giá (2025) tới tự động hóa bằng Agents (2025–2026); không thuộc hãng làm model nền và có thể dùng thử/đối chiếu review thực tế dễ dàng.

---

## §1 Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao đây là nước đi lớn | Link |
| :--- | :--- | :--- | :--- | :--- |
| 11/2022 | Ra mắt Notion AI (private alpha theo danh sách chờ) | Làn sóng AI tạo sinh bùng nổ (ngay trước khi ChatGPT ra mắt đại trà), các công cụ ghi chú/tài liệu đứng trước nguy cơ bị coi là lỗi thời | Đưa AI trực tiếp vào trình soạn thảo nơi người dùng đang viết, mở đầu việc tích hợp AI tại chỗ thay vì mở tab chat riêng | https://www.notion.com/blog/introducing-notion-ai |
| 11/2023 | Ra mắt Notion AI Q&A (hỏi đáp dựa trên toàn bộ workspace) | Các công cụ viết AI đơn thuần dễ bị ChatGPT thay thế; doanh nghiệp cần tìm nhanh thông tin nằm rải rác trong kho tài liệu nội bộ | Chuyển Notion AI từ "công cụ viết/sửa văn bản" sang "lớp tìm kiếm và tổng hợp tri thức riêng" dựa trên phân quyền sẵn có của workspace | https://www.notion.com/blog/introducing-q-and-a |
| 05/2025 | Ngừng bán lẻ gói add-on Notion AI ($10) cho khách mới, gộp trọn bộ AI vào gói Business ($20/tháng) | Nhiều công cụ văn phòng và hãng model tích hợp sẵn AI vào gói tiêu chuẩn; việc bán lẻ add-on khiến tỷ lệ dùng bị phân mảnh | Biến AI thành tính năng mặc định của phân khúc đội nhóm/doanh nghiệp và nâng giá trị đơn hàng trên mỗi ghế người dùng | https://www.cloudzero.com/blog/notion-ai-pricing/ |
| 09/2025 | Ra mắt Notion 3.0 với AI Agents (và sau đó là Custom Agents tính phí theo credit năm 2026) | Ngành AI dịch chuyển từ chatbot hỏi đáp sang agent tự thực thi nhiều bước trên công cụ làm việc | Cho phép AI không chỉ trả lời mà còn tự tạo trang, chỉnh sửa database, chạy quy trình nhiều bước trong Notion và công cụ kết nối | https://www.notion.com/blog/introducing-notion-3-0 |

---

## §2 JTBD và bốn lực

- **JTBD chính:** Khi đang quản lý hàng chục tài liệu dự án, ghi chú họp và bảng theo dõi công việc trong một nhóm, tôi muốn tìm nhanh câu trả lời chính xác, tóm tắt đầu việc và cập nhật trạng thái ngay trên hệ thống dữ liệu sẵn có, để cả nhóm nắm cùng một ngữ cảnh và hành động ngay mà không phải lục tìm thủ công hay copy nội dung qua lại giữa nhiều công cụ.
- **Cách làm cũ:** Dùng thanh tìm kiếm từ khóa truyền thống rồi mở từng trang đọc lướt; hỏi trực tiếp đồng nghiệp trên Slack/chat; tự đọc biên bản họp để lọc việc cần làm; hoặc copy đoạn văn bản sang ChatGPT/Claude để tóm tắt rồi dán ngược lại vào Notion.

| Lực | Phân tích cho Notion AI |
| :--- | :--- |
| **Đẩy** | Kho tài liệu và database càng phình to càng khó tìm thông tin cũ; việc chuyển ngữ cảnh liên tục giữa trang tài liệu và ô chat AI bên ngoài gây đứt mạch và mất cấu trúc định dạng |
| **Kéo** | AI đọc hiểu ngữ cảnh toàn bộ workspace (và các ứng dụng kết nối qua AI Connectors), tôn trọng phân quyền trang, tự điền thuộc tính database (Autofill) và thực thi nhiều bước qua Agents ngay trong không gian làm việc |
| **Thói quen** | Người dùng đã quen dùng miễn phí ChatGPT/Claude ở tab bên cạnh để hỏi đáp/viết lách, hoặc đã có thói quen tự sắp xếp thư mục, lọc database thủ công và không muốn phụ thuộc vào AI |
| **Nỗi lo** | Chi phí bắt buộc nâng lên gói Business ($20/tháng/người) để dùng đầy đủ AI quá cao với nhóm nhỏ/cá nhân; lo ngại tốn thêm Notion Credits với Custom Agents; AI đôi khi tổng hợp lẫn lộn thông tin cũ–mới trong workspace lớn (ghi nhận từ review thực tế trên Reddit/G2) |

- **Lực mạnh nhất:** Với khách hàng đã lưu toàn bộ quy trình và wiki công ty trên Notion, lực **kéo** (nhờ ngữ cảnh dữ liệu sẵn có và thao tác trực tiếp trên database/tài liệu) là mạnh nhất; ngược lại, với người dùng cá nhân hoặc nhóm nhỏ nhạy cảm về giá, lực **nỗi lo** về rào cản gói Business $20/tháng và chi phí credit lại là lực cản lớn nhất khiến họ chọn dùng model nền bên ngoài.

---

## §3 Wrapper hay moat

### Bậc 1 · Bóc lớp (kèm bằng chứng)

- **Model nền:** **Có (đi thuê).** Notion không tự huấn luyện foundation model lớn mà dùng model từ các nhà cung cấp như OpenAI và Anthropic (được liệt kê trong danh sách subprocessors). *Bằng chứng:* Tài liệu chính thức về an toàn AI và danh sách subprocessors của Notion (https://www.notion.com/help/ai-safety).
- **Giao diện và prompt:** **Có.** Tích hợp phím Space/gạch chéo trực tiếp trong block văn bản, nút AI ở góc màn hình, và lệnh Prompt/Autofill gắn thẳng vào từng cột của database. *Bằng chứng:* Trải nghiệm thực tế trong trình soạn thảo Notion và tài liệu hướng dẫn Notion AI.
- **Quy trình:** **Có.** Gắn trực tiếp vào vòng đời làm việc của đội nhóm: ghi chú họp (AI Meeting Notes) → rút ra action items → cập nhật bảng quản lý dự án (Database) → kích hoạt Agents chạy nhiều bước theo luồng công việc. *Bằng chứng:* Công bố Notion 3.0 Agents (https://www.notion.com/blog/introducing-notion-3-0).
- **Tích hợp vào việc hằng ngày:** **Có.** Nằm ngay trong công cụ quản lý tri thức, lịch (Notion Calendar), mail (Notion Mail) và kéo dữ liệu từ Slack, Google Drive, Jira, GitHub thông qua AI Connectors & MCP. *Bằng chứng:* Tài liệu Notion AI Connectors (https://www.notion.com/help/notion-ai-connectors).
- **Dữ liệu riêng của khách:** **Có (rất mạnh).** Toàn bộ wiki nội bộ, lịch sử dự án, quan hệ giữa các bảng dữ liệu (relations/rollups) và sơ đồ phân quyền xem/sửa từng trang của tổ chức nằm sẵn trong Notion. *Bằng chứng:* Cơ chế Q&A và AI Connectors chỉ truy xuất đúng các trang người dùng có quyền xem và lưu vector embeddings riêng (https://www.notion.com/help/notion-ai-connectors).
- **Cách đánh giá chất lượng:** **Có ở mức hệ thống chung, chưa có chuyên gia ngành chấm riêng.** Chất lượng dựa vào khả năng trích dẫn nguồn (citations trỏ về trang/tin nhắn gốc) để người dùng tự kiểm chứng, phản hồi thumbs up/down và các tiêu chuẩn bảo mật doanh nghiệp (SOC 2 Type II, zero data retention ở gói Enterprise). *Bằng chứng:* Phân tích cơ chế trích dẫn nguồn và quyền hạn của Notion AI (https://kipwise.com/blog/notion-ai-connectors-explained).
- **Kênh và lòng tin:** **Có.** Kế thừa cộng đồng hơn 100 triệu người dùng, hệ sinh thái template/creator khổng lồ và cam kết không dùng dữ liệu khách hàng để huấn luyện model mặc định. *Bằng chứng:* Chính sách bảo mật Notion AI (https://www.notion.com/help/ai-safety) và đánh giá thị trường (https://www.allable.ai/blog/notion-ai-review/).
- **Phụ thuộc model:** **Thấp đến trung bình.** Nhờ kiến trúc điều phối nhiều model (kết hợp cả OpenAI và Anthropic) và tự quản lý lớp lưu trữ/tìm kiếm vector embeddings (qua Turbopuffer), Notion có thể hoán đổi hoặc nâng cấp model nền phía sau mà không làm thay đổi cấu trúc dữ liệu của khách. *Bằng chứng:* Thông tin subprocessors của Notion dùng song song nhiều nhà cung cấp LLM (https://trust.notion.com/subprocessors).

- **Nối với §2:** Lớp giúp người dùng làm JTBD tốt nhất là **dữ liệu riêng của khách + quy trình** (vì trả lời đúng ngữ cảnh công ty và cập nhật thẳng vào database). Lớp tạo ra lực giữ mạnh nhất là **dữ liệu riêng + tích hợp vào việc hằng ngày** (toàn bộ wiki, lịch sử dự án và phân quyền của cả tổ chức đã nằm chặt trong Notion, chi phí chuyển đổi sang nơi khác rất cao).

### Bậc 2 · Thử "model ngày mai"

- **Giao diện và prompt (viết nháp, sửa câu, tóm tắt đoạn văn đơn lẻ):** **Bù model yếu (giá trị loại một)** — Model nền của OpenAI, Anthropic hay Google ngày càng viết hay, tóm tắt chuẩn và hiểu lệnh trực tiếp; nếu chỉ dùng để soạn thảo văn bản rời rạc thì lớp này không còn tạo khác biệt.
- **Quy trình (Database Autofill, AI Meeting Notes nối với bảng việc, Custom Agents thao tác trên cấu trúc trang):** **Bền (giá trị loại hai)** — Dù model thông minh hơn, model không tự biết cấu trúc bảng việc, trạng thái dự án hay quy ước vận hành riêng của từng nhóm trong Notion.
- **Tích hợp vào việc hằng ngày (AI Connectors & MCP tôn trọng phân quyền):** **Bền (giá trị loại hai)** — Model nền không tự động có sẵn cầu nối đồng bộ thời gian thực và cơ chế ánh xạ quyền truy cập giữa Notion, Slack, Jira và Drive của doanh nghiệp.
- **Dữ liệu riêng của khách (Wiki, relations giữa các database, lịch sử chỉnh sửa):** **Bền (giá trị loại hai)** — Model mạnh đến đâu cũng không tự sinh ra tri thức nội bộ và dữ liệu vận hành tích lũy nhiều năm của một công ty.
- **Kênh và lòng tin (Chứng chỉ doanh nghiệp, zero data retention, thói quen của cả team):** **Bền (giá trị loại hai)** — Doanh nghiệp không dễ chuyển toàn bộ kho tài liệu mật sang một công cụ mới chỉ vì model ở nơi khác nhỉnh hơn vài điểm benchmark.

### Bậc 3 · Thử "chép trong 6 tháng"

- **Để chép được các lớp bền này, đối thủ hoặc hãng model cần gì?** Không chỉ cần model giỏi hay giao diện đẹp, họ cần: (1) thuyết phục cả tổ chức di dời hàng nghìn trang tài liệu và cấu trúc database phức tạp sang hệ thống mới; (2) xây dựng hạ tầng đồng bộ phân quyền chi tiết tới từng trang/cột dữ liệu; và (3) thời gian nhiều năm để hình thành thói quen làm việc chung của cả đội nhóm.
- **Đã có hãng model nào bước vào mảng này chưa?** **Có.** OpenAI đã ra mắt **ChatGPT Canvas** (không gian soạn thảo/chỉnh sửa tài liệu cạnh tranh trực tiếp với tính năng viết của Notion: https://openai.com/index/introducing-canvas/) và **ChatGPT Connectors / Enterprise** kết nối Google Drive, Slack, SharePoint; Anthropic ra mắt **Claude Artifacts** và **Projects** cho phép lưu kho tài liệu ngữ cảnh riêng của nhóm (https://www.anthropic.com/news/projects).
- **Mức độ ghép khớp giữa các lớp:** Các lớp của Notion ghép khớp rất chặt với nhau: **Dữ liệu riêng** (trang & database) ↔ **Phân quyền** ↔ **Quy trình** (Agents/Autofill) ↔ **Tích hợp hằng ngày** (Lịch, Mail, Connectors). Đối thủ có thể sao chép tính năng "chat với tài liệu" hoặc "AI viết nháp" trong vài tháng, nhưng rất khó chép được hệ thống tri thức có cấu trúc (relational databases + wiki) mà khách hàng đã dành nhiều năm xây dựng bên trong Notion.

### Bậc 4 · Kết luận: lớp bọc dày tới đâu?

- **Độ dày:** **Dày** (đặc biệt ở phân khúc đội nhóm/doanh nghiệp đã xây hệ thống dữ liệu trên Notion; chỉ ở mức *mỏng* nếu xét riêng tính năng viết văn bản đơn lẻ cho cá nhân).
- **Câu kết luận:** Lớp bọc của Notion **dày**, vì lợi thế của họ không nằm ở câu prompt viết hay tóm tắt đoạn văn, mà nằm ở việc ghép khớp chặt chẽ kho dữ liệu riêng có cấu trúc của tổ chức, cơ chế phân quyền và quy trình tự động hóa (Database Autofill, Agents) ngay nơi người dùng làm việc mỗi ngày. Kết luận này sai nếu các hãng model nền (như OpenAI, Google hoặc Microsoft) tạo ra được một không gian làm việc kiêm cơ sở dữ liệu tri thức đủ tốt và cung cấp công cụ chuyển đổi dữ liệu tự động khiến các doanh nghiệp chấp nhận rời bỏ Notion hàng loạt.

---

## §4 Dự đoán

- **Dự đoán (6–12 tháng tới):** Notion sẽ tiếp tục dịch chuyển trọng tâm sản phẩm và doanh thu từ "AI viết/hỏi đáp theo lượt" sang **hệ sinh thái Custom Agents và tự động hóa quy trình liên ứng dụng (tính phí theo mức sử dụng/credit)**, đồng thời siết chặt chuẩn kết nối qua MCP để biến Notion thành "bộ nhớ trung tâm" cho cả AI của Notion lẫn các AI bên ngoài.
- **Dựa trên lớp ở §3:** Đầu tư mạnh vào hai lớp bền là **quy trình** (Agents thực thi nhiều bước trên database) và **dữ liệu riêng / tích hợp** (AI Connectors, MCP), đồng thời giảm sự phụ thuộc thương mại vào lớp **giao diện viết văn bản đơn lẻ** vốn đang là giá trị "bù model yếu".
- **Lập luận:** Điều này nối tiếp trực tiếp hai nước đi ở **§1** (gộp AI cơ bản vào gói Business từ 05/2025 để phổ cập cho toàn bộ workspace, sau đó ra mắt Notion 3.0 Agents và cơ chế credit để kiếm tiền từ tác vụ tự động hóa sâu) và đánh trúng lực **kéo** ở **§2** (giải quyết việc tự động cập nhật công việc, tổng hợp dữ liệu liên phòng ban mà người dùng không thể làm nhanh bằng cách copy-paste sang chatbot rời).

---

## §5 AI log

| Việc | AI hay bạn? | Kiểm lại thế nào |
| :--- | :--- | :--- |
| Lên cấu trúc khung 5 phần theo đúng rubric đề bài Lab Ngày 16 | AI | Đối chiếu từng tiêu đề, trọng số điểm (§1: 10đ, §2: 30đ, §3: 40đ, §4: 10đ, §5: 10đ) và các từ khóa bắt buộc với file đề bài gốc |
| Tra cứu các mốc timeline của Notion AI (11/2022, 11/2023, 05/2025, 09/2025) và thông tin subprocessors | AI hỗ trợ tìm nguồn, bạn chọn lọc 4 mốc lớn nhất | Mở trực tiếp từng đường link blog chính thức của Notion (`notion.com/blog/...`), trang trợ giúp (`notion.com/help/...`) và bài phân tích giá để xác nhận đúng ngày tháng và nội dung |
| Tổng hợp các phàn nàn thực tế của người dùng về giá gói Business $20 và credit Agents | AI tìm thảo luận trên Reddit/blog review, bạn tự đối chiếu trải nghiệm dùng Notion | Đọc lại các bình luận thực tế về rào cản gói Business $20/tháng và đối chiếu với trải nghiệm sử dụng Notion miễn phí/Plus của bản thân |
| Phân tích 8 lớp ở §3, gắn nhãn *bù model yếu* / *bền*, viết câu kết luận có vế "sai nếu" và dự đoán ở §4 | Bạn tự phán đoán dựa trên khung lý thuyết video 01–09 (AI hỗ trợ diễn đạt mạch lạc) | Tự đặt câu hỏi "model ngày mai" và "chép trong 6 tháng" cho từng lớp; kiểm tra lại xem câu kết luận và dự đoán đã trỏ đúng về lớp bền ở §3 và nước đi ở §1 chưa |