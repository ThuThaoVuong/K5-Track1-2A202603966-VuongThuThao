# Teardown · Figma

Họ tên: Vương Thu Thảo · Mã học viên: 2A202603966 · 

Tên sản phẩm: Figma

Công ty phát triển: Figma, Inc.

Phạm vi nghiên cứu: Các tính năng AI trong Figma, tập trung vào hỗ trợ thiết kế giao diện, tìm kiếm tài nguyên thiết kế, tạo prototype và chuyển đổi ý tưởng thành sản phẩm tương tác.

Lý do lựa chọn:

- Figma được lựa chọn vì AI ngày càng đóng vai trò quan trọng trong quy trình thiết kế sản phẩm số. Thay vì chỉ cung cấp khả năng tạo nội dung bằng AI, Figma tích hợp AI trực tiếp vào môi trường làm việc thiết kế, hỗ trợ người dùng từ khâu lên ý tưởng, tạo giao diện đến xây dựng prototype.

- Sản phẩm có nhiều cột mốc phát triển AI được công bố công khai, đồng thời có thể trải nghiệm trực tiếp để đánh giá mức độ hữu ích của các tính năng.

## §1. Timeline

Ít nhất 3 nước đi lớn. Mỗi nước đi ghi: thời điểm, nước đi, bối cảnh lúc đó, vì sao đây là nước đi lớn, link.

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao đây là nước đi lớn | Link |
|---|---|---|---|---|
| **26/06/2024** | **Figma công bố Figma AI** tại Config 2024, giới thiệu các tính năng như Make Designs, Make Prototype, Visual Search, đổi tên layer tự động và hỗ trợ viết nội dung. | Các công cụ AI tạo sinh đang phát triển nhanh sau sự phổ biến của ChatGPT. Người dùng bắt đầu kỳ vọng AI không chỉ tạo văn bản, hình ảnh mà còn hỗ trợ trực tiếp công việc thiết kế. | Đưa AI trực tiếp vào quy trình thiết kế sẵn có, giúp người dùng tìm tài nguyên, tạo bản thiết kế ban đầu và giảm các thao tác thủ công. | [Figma – Meet Figma AI (26/06/2024)](https://www.figma.com/blog/introducing-figma-ai/) |
| **24/09/2024** | **Giới thiệu lại Make Designs với tên First Draft**, sau khi tạm dừng tính năng Make Designs vì kết quả tạo ra có thiết kế quá giống một số ứng dụng hiện có. | Sau khi ra mắt thử nghiệm, Figma phát hiện vấn đề liên quan đến hệ thống thiết kế nền khiến kết quả AI có mức độ tương đồng không phù hợp với sản phẩm hiện có. Người dùng cũng cần kết quả AI có thể chỉnh sửa và sử dụng tiếp, thay vì chỉ là hình ảnh tham khảo. | Figma chuyển trọng tâm từ tạo giao diện hoàn chỉnh sang tạo bản nháp để nhà thiết kế tiếp tục chỉnh sửa, thể hiện sự ưu tiên chất lượng và vai trò kiểm soát của con người. | [Figma – Building a better First Draft (24/09/2024)](https://www.figma.com/blog/figma-ai-first-draft/) |
| **07/05/2025** | **Ra mắt Figma Make**, công cụ chuyển prompt và thiết kế có sẵn thành prototype hoặc ứng dụng tương tác; đồng thời Figma công bố mở rộng nền tảng với Figma Sites, Figma Draw và Figma Buzz. | Các model AI tạo sinh và lập trình như Claude ngày càng có khả năng tạo giao diện, sinh mã và xây dựng sản phẩm từ mô tả ngôn ngữ tự nhiên. Ranh giới giữa thiết kế và phát triển sản phẩm bắt đầu thu hẹp. | Mở rộng vai trò của Figma từ công cụ thiết kế giao diện sang nền tảng giúp người dùng biến ý tưởng thành sản phẩm tương tác; Figma Make ban đầu sử dụng Claude 3.7 Sonnet. | [Figma – Introducing Figma Make (07/05/2025)](https://www.figma.com/blog/introducing-figma-make/) |
| **24/07/2025** | **Đưa Figma AI và Figma Make ra khỏi giai đoạn beta**, mở quyền trải nghiệm Figma Make rộng rãi hơn; bổ sung khả năng kết nối thư viện thiết kế và Supabase. | Sau giai đoạn thử nghiệm, nhu cầu không chỉ dừng ở việc tạo prototype mà còn hướng tới sản phẩm tương tác có tính nhất quán về giao diện và có thể kết nối dữ liệu. | Chuyển AI từ tính năng thử nghiệm sang trải nghiệm được cung cấp rộng rãi, đồng thời tăng khả năng kết nối prototype với hệ thống thiết kế và backend. | [Figma – Figma Make is now available to all users (24/07/2025)](https://www.figma.com/blog/figma-make-general-availability/) |


Qua các cột mốc trên, có thể thấy Figma AI phát triển theo ba hướng chính:

1. **Tích hợp AI vào công việc thiết kế:** Hỗ trợ tìm kiếm tài nguyên, tạo nội dung và tự động hóa thao tác.
2. **Hỗ trợ nhà thiết kế tạo bản nháp:** AI giúp bắt đầu nhanh hơn, nhưng người dùng vẫn cần đánh giá và chỉnh sửa kết quả.
3. **Mở rộng từ thiết kế sang tạo sản phẩm tương tác:** Figma Make giúp biến prompt hoặc thiết kế có sẵn thành prototype và ứng dụng có thể trải nghiệm.

**Nhận định ban đầu:** Figma không chỉ cạnh tranh bằng khả năng của model AI mà còn có lợi thế tiềm năng từ môi trường thiết kế, thư viện thành phần, quy trình cộng tác và khả năng kết nối các bước từ ý tưởng đến prototype.

## §2. JTBD và bốn lực

JTBD theo mẫu "Khi …, tôi muốn …, để …" và cách cũ người dùng từng làm. Bốn lực: đẩy, kéo, thói quen, nỗi lo. Lực nào mạnh nhất, vì sao.

### 2.1. JTBD chính

**JTBD:**

"Khi cần thiết kế giao diện website hoặc ứng dụng và phối hợp với những người khác trong quá trình phát triển sản phẩm, tôi muốn tạo thiết kế, xây dựng prototype và nhận phản hồi trên cùng một nền tảng, để cả nhóm thống nhất về giao diện và trải nghiệm người dùng trước khi bắt đầu lập trình."

**Cách người dùng giải quyết trước đây:**

- Sử dụng Adobe Photoshop, Illustrator hoặc Sketch để thiết kế giao diện.
- Lưu và gửi file thiết kế cho các thành viên qua email hoặc công cụ chia sẻ file.
- Xuất ảnh hoặc gửi ảnh chụp màn hình để trao đổi và nhận phản hồi.
- Sử dụng công cụ khác như Zeplin để bàn giao thiết kế cho lập trình viên.
- Sử dụng thêm công cụ hoặc quy trình riêng để mô phỏng và kiểm tra tương tác.

### 2.2. Phân tích bốn lực

| Lực | Phân tích đối với Figma |
|---|---|
| **Đẩy (Push)** | Sự phát triển của các công cụ thiết kế AI như Claude Design và Google Stitch tạo ra thêm lựa chọn thay thế Figma. Người dùng có thể mô tả yêu cầu bằng ngôn ngữ tự nhiên để AI tạo giao diện và prototype mà không cần thực hiện toàn bộ thao tác thiết kế thủ công. Điều này làm giảm rào cản khi thử nghiệm các công cụ mới và tạo áp lực cạnh tranh lên Figma. |
| **Kéo (Pull)** | Figma cung cấp môi trường thiết kế trực quan, hỗ trợ cộng tác thời gian thực, chia sẻ thiết kế, bình luận và tạo prototype trên cùng một nền tảng. Ngoài ra, các tính năng AI hỗ trợ tạo và chỉnh sửa thiết kế giúp rút ngắn thời gian thực hiện công việc. |
| **Thói quen (Habit)** | Người dùng đã quen với giao diện, thao tác, component, plugin và design system của Figma. Nhiều nhóm thiết kế đã xây dựng thư viện thiết kế, quy trình làm việc và cách phối hợp giữa designer, developer trên nền tảng này. Việc chuyển sang công cụ khác có thể đòi hỏi thời gian làm quen, chuyển đổi tài nguyên và điều chỉnh quy trình hiện tại. |
| **Nỗi lo (Anxiety)** | Người dùng lo ngại Figma có thể hoạt động chậm hoặc thiếu ổn định khi xử lý các dự án lớn với nhiều component, layer và thành viên cộng tác. Bên cạnh đó, chi phí sử dụng có thể tăng khi mở rộng nhóm hoặc cần các tính năng nâng cao. Việc phụ thuộc vào Internet và giới hạn AI credits cũng khiến người dùng lo ngại quá trình thiết kế bị gián đoạn hoặc không thể khai thác AI liên tục khi cần. |

### 2.3. Lực mạnh nhất

Theo phân tích trên thì **lực kéo (Pull) vẫn là yếu tố quan trọng giúp Figma thu hút và giữ chân người dùng**.

Figma không chỉ cung cấp công cụ tạo giao diện mà còn kết hợp nhiều hoạt động trong cùng một quy trình, từ thiết kế, xây dựng prototype đến cộng tác và nhận phản hồi. Điều này giúp các thành viên trong nhóm có thể làm việc trên cùng một nguồn thiết kế, hạn chế tình trạng sai lệch phiên bản và giảm thời gian trao đổi.

Mặc dù Claude Design và Google Stitch đang tạo ra áp lực cạnh tranh khi cho phép người dùng tạo giao diện bằng ngôn ngữ tự nhiên nhưng Figma vẫn có lợi thế từ môi trường thiết kế và cộng tác đã được nhiều nhóm sử dụng.

Tuy nhiên, lợi thế này không phải bất biến. Nếu các công cụ AI mới cải thiện khả năng hiểu yêu cầu, chất lượng thiết kế và khả năng cộng tác, người dùng có thể cân nhắc chuyển sang những nền tảng mới, đặc biệt khi chi phí hoặc giới hạn sử dụng AI của Figma trở thành rào cản.

**Kết luận:** Lực kéo từ khả năng thiết kế và cộng tác trong cùng một nền tảng là yếu tố quan trọng nhất giúp Figma thu hút người dùng. Tuy nhiên, thói quen và quy trình đã hình thành trong các nhóm cũng là lực giữ chân đáng kể, trong khi sự phát triển của các công cụ AI thay thế đang làm gia tăng lực đẩy.

### 2.4. Nguồn tham khảo

1. [Claude Design – Anthropic](https://claude.com/product/design)
2. [Google Stitch – Introducing Vibe Design](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/)
3. [Figma – AI Credit Updates FAQ](https://help.figma.com/hc/en-us/articles/42614902212887-AI-credit-updates-FAQ)
4. [Figma – How AI Credits Work](https://help.figma.com/hc/en-us/articles/33459875669015-How-Figma-AI-credits-work)
5. [G2 – Figma Reviews](https://www.g2.com/products/figma/reviews)
6. [Reddit – Figma Design Community](https://www.reddit.com/r/FigmaDesign/)


## §3. Wrapper hay moat

Bóc từng lớp (có hay không, kèm bằng chứng) → thử "model ngày mai" (bền hay bù model yếu) → thử "chép trong 6 tháng" → độ dày lớp bọc và câu kết luận: "Lớp bọc của … [mỏng / vừa / dày], vì … Kết luận này sai nếu …"

### Bậc 1 · Bóc lớp

Kiểm tra 8 lớp của Figma, đánh dấu sản phẩm có lớp đó hay không và ghi bằng chứng cụ thể.

| Lớp | Có? | Bằng chứng |
|---|---|---|
| **Model nền** | Có | Figma sử dụng kết hợp model của bên thứ ba và model riêng. Figma thử nghiệm các model từ OpenAI, Google và một số model mã nguồn mở, sau đó tối ưu chúng cho các tác vụ thiết kế. [Nguồn](https://www.figma.com/ai/our-approach/) |
| **Giao diện và prompt** | Có | Figma AI Agent hỗ trợ tạo và chỉnh sửa thiết kế; Figma Make cho phép chuyển prompt hoặc thiết kế có sẵn thành prototype và ứng dụng web. AI được tích hợp trực tiếp vào môi trường thiết kế. [Nguồn](https://help.figma.com/hc/en-us/articles/23870272542231-Get-started-with-Figma-AI) |
| **Quy trình** | Có | Figma kết hợp thiết kế giao diện, tạo prototype, bình luận, nhận phản hồi, chỉnh sửa và bàn giao cho developer trên cùng nền tảng. |
| **Tích hợp vào việc hằng ngày** | Có | Figma có Dev Mode và tích hợp với các công cụ như VS Code, GitHub, Jira, Storybook. Figma MCP còn cho phép AI coding agent tiếp cận thông tin thiết kế để hỗ trợ lập trình. [Nguồn](https://help.figma.com/hc/en-us/articles/15023124644247-Guide-to-Dev-Mode-in-Figma) |
| **Dữ liệu riêng của khách** | Có | Người dùng và doanh nghiệp có thể lưu trữ file thiết kế, component, thư viện và design system riêng. Những tài nguyên này được hình thành theo nhu cầu và quy trình của từng nhóm. [Nguồn](https://help.figma.com/hc/en-us/articles/17725942479127-Manage-AI-settings-and-content-training-for-your-team-or-organization) |
| **Cách đánh giá chất lượng** | Có, nhưng bằng chứng công khai còn hạn chế | Figma có hoạt động thử nghiệm và tối ưu model cho các tác vụ thiết kế. Tuy nhiên, chưa có đủ bằng chứng công khai để khẳng định Figma sở hữu hệ thống đánh giá chất lượng AI độc quyền hoặc vượt trội so với đối thủ. [Nguồn](https://www.figma.com/ai/our-approach/) |
| **Kênh và lòng tin** | Có | Figma có Figma Community, hệ sinh thái plugin, tài nguyên chia sẻ và tệp khách hàng doanh nghiệp. Đây là những kênh giúp người dùng tiếp cận và tiếp tục sử dụng nền tảng. |
| **Phụ thuộc model** | Có | Figma vẫn sử dụng model từ các nhà cung cấp bên ngoài. Tuy nhiên, việc kết hợp nhiều model giúp Figma linh hoạt hơn thay vì phụ thuộc hoàn toàn vào một nhà cung cấp. [Nguồn](https://www.figma.com/ai/our-approach/) |

**Nối với Bước 2:**

- Lớp giúp người dùng hoàn thành JTBD tốt hơn: giao diện và prompt, quy trình, tích hợp và dữ liệu thiết kế riêng.
- Lớp tạo lực giữ mạnh nhất: quy trình cộng tác và design system. Người dùng không chỉ tạo giao diện mà còn lưu trữ tài nguyên, làm việc với đồng đội và bàn giao thiết kế cho developer trên cùng nền tảng.
- Điều này cũng tạo ra Habit: khi nhóm đã quen với cách làm việc, thư viện và component trong Figma, việc chuyển sang công cụ khác sẽ cần thời gian và công sức.

### Bậc 2 · Thử “model ngày mai”

Giả sử model nền ngày mai có thể tự tạo giao diện website, ứng dụng và prototype với chất lượng rất tốt. Khi đó, những lớp nào của Figma vẫn còn giá trị?

| Lớp sản phẩm có | Model ngày mai | Nhãn |
|---|---|---|
| **Model nền** | Nếu model mới có thể tự tạo giao diện tốt hơn, lợi thế từ việc lựa chọn model hiện tại của Figma có thể giảm đi. | **Bù model yếu** |
| **Giao diện và prompt** | Model có thể tự hiểu prompt và tạo giao diện, nhưng canvas, khả năng chỉnh sửa trực tiếp và điều khiển thiết kế vẫn giúp người dùng làm việc thuận tiện hơn. | **Chủ yếu bù model yếu, một phần bền** |
| **Quy trình** | Model có thể tạo giao diện, nhưng không tự động thay thế toàn bộ quy trình cộng tác, bình luận, quản lý phiên bản, prototype và bàn giao. | **Bền** |
| **Tích hợp vào việc hằng ngày** | Model có thể viết code, nhưng vẫn cần kết nối với IDE, GitHub, công cụ quản lý công việc và hệ thống thiết kế của nhóm. | **Bền** |
| **Dữ liệu riêng của khách** | Model không tự có các component, thư viện và design system riêng của từng doanh nghiệp nếu không được cung cấp quyền truy cập. | **Bền** |
| **Cách đánh giá chất lượng** | Model có thể tự đánh giá kết quả ở một mức độ nhất định, nhưng tiêu chuẩn thiết kế và phản hồi từ người dùng, chuyên gia vẫn có giá trị. | **Bền, nhưng cần thêm bằng chứng** |
| **Kênh và lòng tin** | Model mạnh hơn không tự động tạo ra cộng đồng người dùng, hệ sinh thái plugin và niềm tin của khách hàng doanh nghiệp. | **Bền** |
| **Phụ thuộc model** | Khả năng lựa chọn và phối hợp nhiều model có thể giúp Figma thích ứng khi model mới xuất hiện, nhưng bản thân việc sử dụng model bên ngoài chưa phải lợi thế độc quyền. | **Bù model yếu; khả năng điều phối có tiềm năng bền** |

**Nhận xét:** Những giá trị dễ bị thay thế nhất của Figma là khả năng tạo giao diện bằng AI và các tính năng phụ thuộc trực tiếp vào năng lực model. Ngược lại, quy trình cộng tác, tích hợp developer, dữ liệu thiết kế riêng và hệ sinh thái người dùng vẫn có giá trị ngay cả khi model nền ngày càng mạnh.

### Bậc 3 · Thử “chép trong 6 tháng”

Với những lớp được đánh giá là bền, cần xem đối thủ phải có những gì để sao chép.

| Lớp bền | Đối thủ cần gì để sao chép? | Hãng model đã bước vào mảng này chưa? | Khả năng sao chép trong 6 tháng |
|---|---|---|---|
| **Quy trình** | Cần xây dựng canvas thiết kế, prototype, cộng tác thời gian thực, bình luận và quản lý phiên bản. | Có. Claude Design cho phép tạo thiết kế và prototype; Google Stitch phát triển môi trường thiết kế AI-native và cộng tác. | Trung bình: có thể tạo các tính năng tương tự, nhưng cần thời gian để hoàn thiện toàn bộ quy trình. |
| **Tích hợp vào việc hằng ngày** | Cần kết nối với IDE, GitHub, công cụ quản lý công việc và quy trình bàn giao thiết kế cho developer. | Có. Figma MCP cho phép AI coding agent tiếp cận thông tin thiết kế; Google Stitch cũng hỗ trợ xuất thiết kế sang công cụ phát triển. | Khá cao: cần xây dựng nhiều tích hợp và đảm bảo chúng hoạt động ổn định với quy trình thực tế. |
| **Dữ liệu riêng của khách** | Cần có quyền truy cập vào component, thư viện, design system và tài nguyên riêng của từng doanh nghiệp. | Các công cụ mới đang phát triển khả năng làm việc với design system, nhưng dữ liệu riêng của từng khách hàng vẫn cần được kết nối và cấp quyền. | Cao: dữ liệu khác nhau theo từng khách hàng, không thể sao chép hàng loạt chỉ bằng model. |
| **Cách đánh giá chất lượng** | Cần tiêu chuẩn đánh giá thiết kế, dữ liệu kiểm thử, chuyên gia thiết kế và phản hồi từ người dùng. | Các hãng model có thể cải thiện chất lượng tạo giao diện, nhưng chưa đủ bằng chứng để kết luận họ đã sao chép được toàn bộ quy trình đánh giá của Figma. | Khá cao: cần thời gian tích lũy dữ liệu và xây dựng tiêu chuẩn đánh giá phù hợp. |
| **Kênh và lòng tin** | Cần cộng đồng người dùng, plugin, tài nguyên chia sẻ, quan hệ với doanh nghiệp và sự tin tưởng của khách hàng. | Claude Design và Google Stitch đang mở rộng sản phẩm sang thiết kế, nhưng xây dựng hệ sinh thái người dùng cần thời gian. | Cao: khó hình thành một cộng đồng và mạng lưới người dùng lớn chỉ trong vài tháng. |

**Các nước đi thực tế của đối thủ:**

- **Anthropic – Claude Design:** Ngày 17/04/2026, Anthropic công bố Claude Design, cho phép tạo thiết kế, prototype, slide và tài liệu trực quan bằng Claude. Đây là dấu hiệu một hãng phát triển model đang tiến trực tiếp vào lĩnh vực thiết kế. [Nguồn](https://www.anthropic.com/news/claude-design-anthropic-labs)
- **Google – Stitch:** Ngày 18/03/2026, Google giới thiệu Stitch như một AI-native design canvas, hỗ trợ chuyển mô tả ngôn ngữ tự nhiên thành giao diện, tạo prototype và làm việc với design system. [Nguồn](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/)
- **Google – Stitch Updates:** Ngày 19/05/2026, Google bổ sung cộng tác thời gian thực, tương tác bằng văn bản và giọng nói, cùng khả năng xuất thiết kế sang công cụ phát triển. [Nguồn](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-updates/)

**Các lớp có ghép khớp với nhau không?**

Có. Các lớp của Figma hỗ trợ và củng cố lẫn nhau:

1. Designer xây dựng component và design system trong Figma.
2. Các thành viên trong nhóm sử dụng lại thư viện thiết kế, cộng tác và nhận phản hồi trên cùng nền tảng.
3. Developer sử dụng Dev Mode để kiểm tra thông số và bàn giao thiết kế.
4. Figma MCP cung cấp thông tin thiết kế có cấu trúc cho AI coding agent như Claude Code hoặc Cursor.
5. Nhờ đó, Figma kết nối được công việc thiết kế với công việc lập trình, thay vì chỉ dừng ở việc tạo ra một giao diện đẹp.

Tuy nhiên, Google Stitch cũng đang phát triển khả năng làm việc với design system thông qua tệp DESIGN.md. Vì vậy, lợi thế của Figma có thể bị thu hẹp nếu đối thủ xây dựng được quy trình cộng tác và tích hợp tương tự.

Nguồn:
- [Figma MCP Server](https://developers.figma.com/docs/figma-mcp-server/)
- [Figma MCP Server FAQs](https://help.figma.com/hc/en-us/articles/39252411778583-Figma-MCP-server-FAQs)
- [Google Stitch](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/)

### Bậc 4 · Kết luận: lớp bọc dày tới đâu?

| Độ dày | Dấu hiệu | Đánh giá với Figma |
|---|---|---|
| **Mỏng** | Giá trị chủ yếu ở giao diện và prompt; phần lớn các lớp chỉ có tác dụng bù model yếu. | Không phù hợp hoàn toàn với Figma vì sản phẩm còn có quy trình cộng tác, design system và tích hợp developer. |
| **Vừa** | Có lớp bền như quy trình và tích hợp, nhưng đối thủ vẫn có khả năng sao chép; các lớp chưa tạo thành lợi thế không thể thay thế. | **Phù hợp với Figma.** |
| **Dày** | Nhiều lớp bền ghép khớp: dữ liệu riêng, chuyên môn ngành, chỗ đứng trong công việc hằng ngày và lòng tin. | Chưa đủ bằng chứng để xếp Figma vào mức này vì các đối thủ đang phát triển nhanh và một số lợi thế vẫn có thể bị sao chép. |

**Kết luận:**

Lớp bọc của **Figma vừa**, vì các tính năng AI tạo giao diện có thể bị những model mạnh hơn thay thế, nhưng Figma vẫn có lợi thế từ quy trình cộng tác, design system, tích hợp developer và hệ sinh thái người dùng. Kết luận này sai nếu các hãng model như Anthropic và Google xây dựng được hệ sinh thái cộng tác, quản lý design system và tích hợp developer đủ mạnh để thay thế toàn bộ quy trình hiện tại của Figma.

**Tự đánh giá:** Figma không chỉ là một lớp giao diện bọc quanh model AI, nhưng cũng chưa có đủ bằng chứng để khẳng định đây là một moat dày và khó bị thay thế. Lợi thế của Figma nằm nhiều hơn ở việc kết nối các bước trong quy trình thiết kế và phát triển sản phẩm.

## §4. Dự đoán

Ít nhất 1 dự đoán cho 6–12 tháng tới: dự đoán gì, dựa trên lớp nào ở §3, lập luận.

**Dự đoán:**

Trong 6–12 tháng tới, Figma có khả năng tiếp tục mở rộng các tính năng AI gắn với design system và quy trình thiết kế – lập trình. Cụ thể, Figma có thể cải thiện khả năng để AI hiểu và sử dụng component, biến thiết kế, thư viện riêng của từng nhóm; đồng thời tăng cường kết nối giữa Figma MCP, Dev Mode và các AI coding agent. Mục tiêu là giúp người dùng không chỉ tạo giao diện bằng AI mà còn chuyển thiết kế thành sản phẩm có thể triển khai thực tế.

**Dựa trên lớp nào ở Bước 3?**

Dự đoán này dựa trên hai lớp bền:

- **Quy trình:** Figma muốn duy trì vị trí trong toàn bộ quy trình từ thiết kế, tạo prototype, cộng tác đến bàn giao cho developer.
- **Tích hợp vào việc hằng ngày:** Việc kết nối Figma với VS Code, GitHub và AI coding agent giúp Figma tham gia sâu hơn vào công việc của cả designer và developer.

Đây là những lớp có giá trị lâu dài hơn so với riêng tính năng tạo giao diện bằng AI, bởi model nền ngày càng mạnh có thể khiến khả năng tạo thiết kế bằng prompt trở thành tính năng phổ biến.

**Lập luận từ Bước 1 và Bước 2:**

- Ở Bước 1, Figma đã có Dev Mode và Figma MCP Server để kết nối thông tin thiết kế với các công cụ phát triển phần mềm. Đây là nền tảng để Figma tiếp tục mở rộng kết nối giữa thiết kế và lập trình.
- Ở Bước 2, lực **Push** xuất hiện khi các đối thủ như Claude Design và Google Stitch cung cấp khả năng tạo thiết kế bằng AI, khiến người dùng có thêm lựa chọn thay thế Figma.
- Ngược lại, lực **Pull** của Figma đến từ môi trường thiết kế tích hợp, khả năng cộng tác và hệ thống design system. Đây là những giá trị mà người dùng có thể tiếp tục cần ngay cả khi model AI tạo giao diện ngày càng tốt.

Vì vậy, thay vì chỉ cạnh tranh bằng việc tạo giao diện đẹp hơn, Figma có động lực củng cố những lớp giúp sản phẩm gắn chặt hơn với quy trình làm việc của khách hàng.

**Kiểm chứng dự đoán:**

Trong 6–12 tháng tới, có thể kiểm tra xem Figma có:
- Mở rộng khả năng AI sử dụng design system và component riêng của từng nhóm.
- Cải thiện kết nối giữa Figma MCP, Dev Mode và các công cụ lập trình.
- Bổ sung tính năng giúp chuyển từ thiết kế sang code thuận tiện hơn.


## §5. AI log

Việc AI làm, việc bạn tự làm, bạn đã kiểm lại thế nào.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
|Lựa chọn sản phẩm|Tôi cân nhắc và lựa chọn|Việc lựa chọn sản phẩm cho bài lab này hoàn toàn xuất phát từ trải nghiệm cá nhân, đã từng dùng figma cho công việc|
| Tổng hợp các nước đi lớn của Figma từ changelog và thông tin sản phẩm | AI hỗ trợ tìm kiếm và tổng hợp; tôi lựa chọn các nước đi phù hợp. | Mở lại link nguồn chính thức, đối chiếu ngày tháng và nội dung từng nước đi, loại bỏ thông tin không có bằng chứng xác thực. |
| Phân tích JTBD và bốn lực Push, Pull, Habit, Anxiety | AI hỗ trợ đề xuất và hệ thống hóa nội dung; tôi xem xét và điều chỉnh theo trải nghiệm sử dụng Figma. | Đối chiếu với tính năng thực tế của Figma, Claude Design và Google Stitch; kiểm tra các nhận định về Anxiety qua nguồn đánh giá và thảo luận của người dùng. |
| Bóc tách 8 lớp của Figma | AI hỗ trợ phân tích từng lớp và tìm nguồn tham khảo. | Mở tài liệu chính thức của Figma để kiểm tra các tính năng, tích hợp và cách Figma sử dụng model AI. |
| Gắn nhãn giá trị bền hay bù model yếu | AI đề xuất nhãn và giải thích; tôi xem xét tính hợp lý của từng nhãn. | Tự đặt câu hỏi: nếu model nền ngày mai tự làm được tính năng chính thì lớp đó còn tạo giá trị gì cho khách hàng? |
| Phân tích khả năng đối thủ sao chép trong 6 tháng | AI hỗ trợ tìm hiểu Claude Design, Google Stitch và so sánh các tính năng. | Kiểm tra thông báo chính thức của Anthropic và Google, phân biệt tính năng đã công bố với nhận định về khả năng sao chép. |
| Đưa ra kết luận lớp bọc mỏng, vừa hay dày | AI hỗ trợ lập luận và trình bày; tôi lựa chọn kết luận mức vừa. | Đối chiếu lại các lớp bền, mức độ liên kết giữa chúng và viết thêm vế “sai nếu” để xác định điều kiện có thể làm kết luận không còn đúng. |
| Đưa ra dự đoán 6–12 tháng tới | AI đề xuất hướng dự đoán; tôi lựa chọn hướng Figma tiếp tục đầu tư vào design system và tích hợp developer. | Kiểm tra dự đoán có liên hệ với lớp bền ở Bước 3, nước đi ở Bước 1 và lực Push/Pull ở Bước 2 hay không. |
| Hoàn thiện nội dung và trình bày báo cáo | AI hỗ trợ sắp xếp nội dung theo cấu trúc bài lab; tôi kiểm tra và hoàn thiện bản cuối. | Đối chiếu với yêu cầu của từng bước trong đề bài, kiểm tra link nguồn và điều chỉnh những nhận định chưa có đủ bằng chứng. |
