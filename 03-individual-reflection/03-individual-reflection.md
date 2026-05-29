# 03 — Individual Reflection

**Tên:** Nguyễn Tiến Huân  
**Vai trò trong nhóm hôm nay:** Người đề xuất candidate bài toán Trợ giảng, tham gia phản biện khâu Boundary rủi ro và thiết kế luồng duyệt (Human-in-the-loop) cho sản phẩm nhóm.

---

## 1. Tôi đã tham gia vào phần nào?

| Hoạt động | Tôi đã làm gì? | Kết quả / ảnh hưởng |
|---|---|---|
| Scan cá nhân | Tôi thực hiện scan rộng 9 vấn đề xoay quanh công việc của một Trợ giảng trung tâm tiếng Anh online (từ soạn nhận xét, gửi thông báo, sửa bài speaking đến xử lý kỹ thuật). | Giúp nhóm có một góc nhìn thực tế về các điểm nghẽn vận hành hàng ngày của một cơ sở giáo dục. |
| Pitch Problem Card | Tôi pitch Problem Card #1 về việc Trợ giảng mất hơn 1 tiếng mỗi ngày để soạn nhận xét cá nhân hóa gửi phụ huynh và dễ bị bí ý tưởng. | Nhóm ghi nhận đây là vấn đề có pain point rất thật, tần suất lặp lại cao hàng ngày và metric đo lường tường minh. |
| Challenge bài của bạn khác | Tôi challenge bài viết content tự động của bạn Tới về tính khả thi và độ rõ ràng của điểm đầu/cuối workflow; challenge bài của Thắng về rủi ro khi AI sinh sai kiến thức. | Giúp bạn Tới nhận ra bài toán của bạn bị rộng (thiếu người thứ 3 validate), và giúp Thắng định hình rõ chốt chặn kiểm soát rủi ro cho EduVid. |
| Gom trùng / cluster | Cùng nhóm thảo luận và phân loại các ý tưởng thành các cụm giải pháp. | Phát hiện ra bài của tôi (Nhận xét học sinh) và bài của Thắng (EduVid) có chung bản chất: Sinh nội dung từ tư liệu thô trong giáo dục. |
| Chọn candidate problem | Tôi đồng ý hội tụ về bài toán EduVid AI của Thắng thay vì bài của mình. | Nhóm thống nhất chọn EduVid vì tầm ảnh hưởng lớn hơn (giúp được cả giáo viên/trung tâm) và đầu vào/đầu ra (Tài liệu -> Video) cực kỳ rõ ràng để làm prototype. |
| Validation / research | Tham gia tìm kiếm các công cụ AI hiện có trên thị trường làm về chuyển đổi tài liệu thành bài giảng/video ngắn. | Thấy được khoảng trống thị trường: Chưa có tool nào tối ưu tốt khâu "Review từng bước" cho giáo viên. |
| Workflow nhóm | Phối hợp vẽ luồng Before/After AI cho EduVid AI. | Tách rõ khâu nào AI tự chạy, khâu nào con người phải nhảy vào can thiệp. |
| Problem Statement | Cùng nhóm viết và tối ưu Problem Statement v0 thành v1. | Lượng hóa được metric từ "giúp làm nhanh hơn" thành cụm số liệu cụ thể: Giảm từ 2-4 giờ xuống < 20 phút/video. |
| Rule / Workflow / Agent | Thảo luận để lựa chọn cấp độ ứng dụng AI phù hợp. | Nhóm thống nhất hạ cấp độ từ Agent (ban đầu nghĩ) xuống cấp độ Workflow để kiểm soát chặt chẽ độ chính xác của nội dung. |
| Decision | Tham gia đánh giá bộ tiêu chí checklist cuối cùng. | Đưa ra quyết định "Go" ở mức pilot nhỏ (thử nghiệm trên 1 môn học với 3-5 bài mẫu). |

---

## 2. Tôi đã dùng AI thế nào?

| Phase | Dùng AI để làm gì? | AI hữu ích ở đâu? | AI sai/hời hợt ở đâu? | Tôi sửa gì bằng nhận định của mình? |
|---|---|---|---|---|
| Scan | Gợi ý mở rộng các góc nhìn/lăng kính khác dựa trên bối cảnh Persona Trợ giảng. | Giúp tôi liệt kê nhanh từ 3 ý lên thành 9 ý với các lăng kính đa dạng như: Không thể mở rộng (Unscalable), Thiếu nhất quán. | Một số problem AI gợi ý bị trùng lặp hoặc quá chung chung, không có dấu hiệu thật rõ ràng. | Tôi chọn lọc lại, chỉ giữ những vấn đề có dấu hiệu đau đớn thật (như lỗi mic đầu giờ, chấm bài speaking qua video). |
| Problem Card | Trau chuốt câu chữ, bổ sung các trường thông tin chuẩn hóa theo template. | Giúp viết câu tóm tắt vấn đề (1 câu) rất gãy gọn, logic, chuẩn ngôn ngữ sản phẩm. | AI tự động thêm các giải pháp AI quá sớm vào phần mô tả bottleneck. | Tôi xóa bớt và đưa bottleneck về đúng hiện trạng thuần túy là do con người làm thủ công. |
| Workflow | Nhờ phác thảo luồng text-based flow cho 3 Problem Cards đầu tiên. | Định hình nhanh cấu trúc chuỗi khối trước và sau khi có AI/Rule để so sánh trực quan. | AI thiết kế luồng After AI quá lý tưởng, cho AI tự chạy từ đầu đến cuối mà không có chốt chặn. | Tôi chủ động thêm bước "Trợ giảng đọc review & edit nhẹ" (Human-in-the-loop) để đảm bảo an toàn. |
| Problem Statement | Nhờ AI phản biện bản thảo v0 của nhóm. | AI chỉ ra rất tốt việc nhóm đang viết metric chất lượng (quality) bị mơ hồ và cảm tính. | AI đề xuất chuyển hướng sang build chatbot agent tự động phản hồi luôn cho phụ huynh. | Nhóm bác bỏ ý kiến đó, giữ nguyên bài toán EduVid và sửa lại metric thời gian rõ ràng hơn. |

---

## 3. Reflection câu hỏi mở

- **Tôi học được gì khi nghe top 3 problems của các bạn khác?** Tôi học được từ Thắng cách xác định một bài toán tốt cần có "điểm A" (đầu vào: file tài liệu) và "điểm B" (đầu ra: file video) rất trực quan, đo lường được ngay. Tôi cũng học được từ Quân cách dùng con số tuyệt đối để nhân rộng impact (ví dụ số lượng CV nhân với số phút), điều này khiến bài pitch thuyết phục hơn nhiều so với việc chỉ nói "mất nhiều thời gian".

- **Tôi có thay đổi ý kiến sau khi bị challenge không?** Có. Ban đầu tôi nghĩ bài toán soạn nhận xét của mình là tối ưu nhất vì nó diễn ra hàng ngày. Nhưng sau khi nhóm challenge về mặt quy mô ảnh hưởng (scale) và rủi ro nếu AI viết sai giọng văn với phụ huynh, tôi nhận thấy EduVid AI của Thắng có giá trị thương mại lớn hơn và giải quyết được bài toán nhức nhối hơn cho các trung tâm e-learning, trong khi bản chất cốt lõi của hai bài vẫn tương tự nhau.

- **Điều khó nhất khi viết Problem Statement là gì?** Điều khó nhất là bóc tách và lượng hóa chính xác sự thay đổi của Metric (Success Metric) và phân định ranh giới (Boundary) rõ ràng xem việc gì giao cho AI, việc gì bắt buộc phải giữ lại quyền quyết định cho Giáo viên.

- **Nếu làm lại, tôi sẽ challenge nhóm mạnh hơn ở điểm nào?** Tôi sẽ challenge mạnh hơn ở khâu "Dữ liệu đầu vào" (Input data) của EduVid. Chúng ta cần làm rõ xem tài liệu thô của giáo viên (PDF, Slide cũ) có cần phải tuân theo một format chuẩn nào không, vì nếu tài liệu đầu vào quá lộn xộn, AI sẽ xử lý kém và giáo viên lại mất thêm một khoảng thời gian dài để "dọn dẹp" data trước khi đưa vào hệ thống.

---

## 4. Kiểm tra hiểu bài (tự giải thích mạch logic)

- **Problem → Workflow:** Điểm nghẽn (bottleneck) lớn nhất của EduVid nằm ở bước *Giáo viên phải tự chuyển hóa tài liệu thô thành Slide bài giảng và viết kịch bản nói (script)*. Bước này ngốn từ 2–4 tiếng cho mỗi video vì đòi hỏi tư duy sư phạm kết hợp kỹ năng thiết kế, khiến họ không thể sản xuất bài giảng hàng loạt được.
- **Metric:** Phát biểu "< 20 phút/video" tốt hơn rất nhiều so với từ "nhanh hơn" vì nó cung cấp một con số baseline định lượng, có thể kiểm chứng (verify) được ngay lập tức trong thực tế khi chạy thử nghiệm sản phẩm (pilot), từ đó tính toán được ROI (tỷ suất hoàn vốn) và thời gian tiết kiệm cụ thể của giáo viên.
- **Boundary:** AI được cấp quyền: Đọc hiểu tài liệu, trích xuất ý chính, tự động thiết kế bố cục slide nháp và sinh kịch bản nói tương ứng. Giáo viên giữ lại quyền tối cao: Duyệt/chỉnh sửa nội dung slide, duyệt giọng đọc, chỉnh sửa script chuyên môn và nhấn nút ra lệnh xuất bản video cuối cùng. AI tuyệt đối không được tự ý gửi hay xuất bản video khi chưa có lệnh của giáo viên.