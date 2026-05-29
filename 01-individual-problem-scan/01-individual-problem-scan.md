# 01 — Individual Problem Scan

**Tên:** Nguyễn Tiến Huân

**Bối cảnh nhân vật:** Trợ giảng ở một trung tâm tiếng Anh online cho học sinh tiểu học. Công việc hàng ngày bao gồm: gửi thông báo nhận xét vào lớp cho phụ huynh, điểm danh học sinh, hỗ trợ giáo viên, phụ huynh và học sinh giải quyết các vấn đề kỹ thuật, và gửi nhận xét chi tiết về buổi học ngày hôm đó.

## Bảng scan

| # | Lăng kính | Problem quan sát được | Ai đang đau? | Dấu hiệu thật |
|---|---|---|---|---|
| 1 | Mất thời gian, Lặp lại | Soạn nhận xét cá nhân hóa cho từng học sinh gửi phụ huynh sau buổi học. | Trợ giảng, phụ huynh | Mất khoảng 1 tiếng thêm giờ mỗi ngày; Lặp lại mỗi ngày, trừ những ngày nghỉ. |
| 2 | Lặp lại | Ghi và gửi thông báo (lịch học, nhắc bài, link lớp) vào nhóm lớp cho phụ huynh. | Trợ giảng, phụ huynh | Tốn khoảng 10-15 phút/ngày (khoảng 75 phút/tuần). |
| 3 | Mất thời gian | Tổng hợp nhận xét cuối khóa cho học sinh từ lịch sử các buổi học trước đó. | Giáo viên, Trợ giảng, Phụ huynh | Mất thêm khoảng 45 phút cho mỗi lớp khi kết thúc khóa học. |
| 4 | Phức tạp, Dễ sai sót | Xử lý sự cố kỹ thuật đầu giờ (lỗi mic, lỗi camera, không vào được Zoom/ClassIn) cho nhiều phụ huynh cùng lúc. | Trợ giảng, Phụ huynh, Học sinh | 10-15 phút đầu giờ bị hỗn loạn; trợ giảng phải chat liên tục với 3-4 phụ huynh, làm lớp học bị trễ giờ. |
| 5 | Thiếu thông tin, Chán | Theo dõi, thu thập và thống kê danh sách học sinh nộp/chưa nộp bài tập về nhà qua Zalo. | Trợ giảng | Phải lội tin nhắn group, tải từng file ảnh bài tập về đối chiếu, tốn 30 phút/lớp và dễ sót bài của học sinh. |
| 6 | Không thể mở rộng | Chấm và sửa chi tiết bài tập nói (Speaking homework) qua video ngắn của học sinh tiểu học. | Giáo viên, Học sinh | Tốn 5-7 phút/học sinh để nghe, ghi lại lỗi phát âm và quay/ghi âm mẫu sửa lại. Lớp 9 bạn mất gần 1 tiếng. |
| 7 | Chậm trễ  | Trả lời các câu hỏi lặt vặt của phụ huynh ngoài giờ làm việc (ví dụ: 10h-11h đêm) về bài tập hoặc lộ trình học. | Giáo viên, Trợ giảng, Phụ huynh | Phụ huynh nhắn tin lúc muộn; trả lời chậm thì họ không hài lòng, trả lời ngay thì ảnh hưởng đời sống cá nhân. |
| 8 | Thiếu nhất quán | Duy trì năng lượng và giọng văn tích cực, động viên khi viết nhận xét cho các lớp ca muộn (9h-10h tối). | Trợ giảng, Phụ huynh | Nhận xét ca muộn thường bị ngắn, khô khan hoặc rập khuôn hơn ca sớm do trợ giảng đã mệt mỏi. |
| 9 | Lãng phí | Tải video ghi hình buổi học (Class recordings), đổi tên đúng cú pháp, upload lên Youtube và gửi cho phụ huynh. | Giáo viên | Tốn dung lượng máy tính, mất 15-20 phút chờ render/upload sau mỗi ca học muộn. |

## Top 3 Problem Cards

### Problem Card #1
**Problem 1 câu:** Trợ giảng mất khoảng 1 tiếng ngoài giờ mỗi ngày để soạn nhận xét cá nhân hóa cho từng học sinh, dễ bị "bí ý" khi viết liên tục.

**Actor:** Trợ giảng tại trung tâm tiếng Anh online cho học sinh tiểu học.

**Thời điểm / bối cảnh:** Sau mỗi buổi học, trước khi gửi báo cáo cho phụ huynh (thường buổi tối hoặc cuối ngày).

**Current workflow:**
1. Điểm danh học sinh
2. Ghi nhớ tình hình từng học sinh (participation, lỗi sai, thái độ)
3. Soạn nhận xét riêng cho từng học sinh
4. Điều chỉnh giọng văn phù hợp
5. Kiểm tra chính tả, format, đúng ngày giờ, buổi học
6. Gửi vào group lớp / hệ thống

**Bottleneck:** Bước 3 - viết nhận xét cá nhân hóa mất nhiều thời gian, dễ bị "bí ý".

**Impact:** Mất khoảng 1 tiếng/ngày cho mỗi trợ giảng. Nếu 1 trợ giảng phụ trách 2-3 lớp -> 60-90 phút ngoài giờ. Dễ burnout, chất lượng nhận xét không đồng đều.

**Success metric:** Giảm thời gian từ khoảng 1 tiếng xuống < 20 phút/ngày. Vẫn giữ mức độ cá nhân hóa cho từng học sinh. Không có phàn nàn từ phụ huynh.

**Non-AI alternative:** Template nhận xét theo dạng checklist. Copy paste kết hợp chỉnh sửa, hạn chế dễ bị lặp.

**AI hypothesis:** AI generate nhận xét dựa trên input (điểm danh, ghi chú nhanh). Trợ giảng chỉ edit nhẹ.

**Quick gut:**
- [ ] No AI / process fix
- [ ] Rule
- [x] Workflow
- [ ] Agent
- [ ] Chưa biết

**Draft Workflow #1:**

**CURRENT STATE**

[B1: Điểm danh học sinh] 
       
[B2: Ghi chép/Ghi nhớ nhanh tình hình học tập (lỗi sai, thái độ)] 
       
[B3: TỰ SOẠN NHẬN XÉT CHI TIẾT TỪNG BẠN]  <-- 🛑 [BOTTLENECK: Mất thời gian nhất, dễ bí ý]
       
[B4: Tự chỉnh sửa giọng văn cho khéo léo, phù hợp phụ huynh]
       
[B5: Kiểm tra lại chính tả, format, thông tin buổi học]
       
[B6: Gửi vào group lớp / hệ thống trung tâm]

**FUTURE STATE**

[B1: Điểm danh học sinh] 
       
[B2: Nhập ghi chú nhanh dạng từ khóa thô] (Ví dụ: "Nam: nói tốt, sai phát âm âm s, hơi mất tập trung")
       
[B3: AI TỰ ĐỘNG GENERATE DRAFT NHẬN XÉT CHI TIẾT] <-- ✨ [AI Step: Sinh giọng văn chuẩn, cá nhân hóa]
       
[B4: Trợ giảng ĐỌC REVIEW & EDIT NHẸ] <-- 🎯 [Human-in-the-loop: Chốt chặn kiểm soát rủi ro]
       
[B5: Gửi vào group lớp / hệ thống trung tâm]

---

### Problem Card #2
**Problem 1 câu:** Trợ giảng mất thời gian lặp lại việc copy, sửa format và gửi thông báo lịch học vào nhóm lớp hàng ngày.

**Actor:** Trợ giảng.

**Thời điểm / bối cảnh:** Trước buổi học mỗi ngày và đầu giờ học.

**Current workflow:**
1. Soạn nội dung thông báo (lịch học, nhắc bài, link lớp)
2. Copy format từ ngày trước
3. Gửi vào group phụ huynh

**Bottleneck:** Không có bottleneck kỹ thuật lớn, nhưng tính lặp cực cao gây chán.

**Impact:** Tốn khoảng 10-15 phút/ngày (khoảng 75 phút/tuần cho mỗi trợ giảng).

**Success metric:** Giảm thời gian xuống < 5 phút/ngày.

**Non-AI alternative:** Template cố định, Automation bằng tool.

**AI hypothesis:** AI generate message từ lịch học, nội dung thông báo trong nhóm lớp.

**Quick gut:**
- [ ] No AI / process fix
- [x] Rule
- [ ] Workflow
- [ ] Agent
- [ ] Chưa biết

**Draft Workflow #2:**

**CURRENT STATE**

[B1: Xác định nội dung cần thông báo (Lịch học, link Zoom, bài tập về nhà)]

[B2: Tìm và copy mẫu thông báo từ ngày hôm trước]

[B3: SỬA THỦ CÔNG CÁC TRƯỜNG THÔNG TIN] <-- 🛑 [BOTTLENECK: Tính lặp lại cực cao, dễ quên sửa ngày/link]

[B4: Gửi thủ công vào group phụ huynh]

**FUTURE STATE**

[B1: Điền thông tin buổi học vào bảng quản lý tập trung (Excel/Hệ thống)]

[B2: TOOL TỰ ĐỘNG ĐỔ DATA VÀO TEMPLATE CÓ SẴN] <-- 🤖 [Rule-based Step: Không cần AI, dùng Rule để tự động hóa]

[B3: Trợ giảng click phê duyệt hoặc Hệ thống tự động hẹn giờ gửi]
       
[B4: Tin nhắn tự động gửi vào group phụ huynh]

---

### Problem Card #3
**Problem 1 câu:** Cuối khóa học, Giáo viên và Trợ giảng phải lật tìm lại nhận xét từng buổi để tổng hợp thành report tổng kết rất mất thời gian.

**Actor:** Giáo viên + Trợ giảng.

**Thời điểm / bối cảnh:** Cuối khóa học (sau 1-3 tháng).

**Current workflow:**
1. Xem lại toàn bộ progress của học sinh
2. Tìm lại nhận xét từng buổi
3. Tổng hợp điểm mạnh / điểm yếu
4. Viết nhận xét tổng kết
5. Điều chỉnh giọng văn phù hợp phụ huynh
6. Gửi báo cáo

**Bottleneck:** Bước 2, 3 và 4 (tìm lại, tổng hợp, viết nhận xét) mất thời gian nhiều nhất.

**Impact:** Khoảng 45 phút/lớp. Nếu 5 lớp -> khoảng 4 tiếng mỗi kỳ.

**Success metric:** Giảm thời gian < 15 phút/lớp. Nội dung vẫn đúng và có giá trị, không bị phụ huynh phản hồi tiêu cực.

**Non-AI alternative:** Dùng template report nhưng không tận dụng những nhận xét hàng ngày đã gửi trong nhóm lớp.

**AI hypothesis:** AI đọc tin nhắn nhận xét hàng ngày và tự động tổng kết thái độ, năng lực học tập của từng học sinh.

**Quick gut:**
- [ ] No AI / process fix
- [ ] Rule
- [ ] Workflow
- [x] Agent
- [ ] Chưa biết

**Draft Workflow #3:**

**CURRENT STATE**

[B1: Xem lại tiến độ tổng quát của lớp học]
       
[B2: LỘI LẠI TIN NHẮN/LỊCH SỬ NHẬN XÉT CỦA 10-20 BUỔI CŨ] <-- 🛑 [BOTTLENECK: Mất thời gian, dễ bỏ sót dữ liệu]
       
[B3: TỰ CÂN ĐỐI, TỔNG HỢP ĐIỂM MẠNH & ĐIỂM YẾU] <-- 🛑 [BOTTLENECK: Đòi hỏi tư duy tổng hợp lớn]
       
[B4: Tự viết báo cáo tổng kết cuối khóa]
       
[B5: Sửa lại format, kiểm tra lỗi chính tả]
       
[B6: Gửi báo cáo chính thức cho phụ huynh]

**FUTURE STATE**

[B1: Export/Copy toàn bộ lịch sử nhận xét các buổi học cũ vào hệ thống]
       
[B2: AI ĐỌC, TRÍCH XUẤT VÀ TỔNG HỢP XU HƯỚNG] <-- ✨ [AI Step: Phân tích và tìm ra điểm mạnh/yếu nổi bật]
       
[B3: AI TỰ ĐỘNG SOẠN THẢO BẢN DRAFT REPORT CUỐI KHÓA] 
       
[B4: Giáo viên & Trợ giảng ĐỌC REVIEW, DUYỆT HOẶC ĐIỀU CHỈNH CHUYÊN MÔN] <-- 🎯 [Human-in-the-loop]
       
[B5: Xuất file báo cáo (PDF/Link) gửi phụ huynh]

---

## Chọn card muốn pitch nhất

**Card tôi muốn pitch nhất:**
Problem Card #1

**Vì sao:**
- **Pain point đủ lớn và tần suất cao:** Đây là công việc diễn ra hàng ngày (daily routine). Việc phải tăng ca từ 60-90 phút mỗi tối chỉ để viết nhận xét khiến trợ giảng dễ bị quá tải (burnout), dẫn đến chất lượng nhận xét gửi phụ huynh ở các lớp muộn có xu hướng bị giảm sút hoặc lặp khuôn.
- **Workflow và Metric rất rõ ràng:** Bài toán này có actor cụ thể, các bước thực hiện tường minh và có baseline thời gian đo lường được (1 tiếng so với mục tiêu <20 phút).
- **Phù hợp với thế mạnh của AI:** Bài toán thuộc lăng kính "Mất thời gian & Lặp lại", cực kỳ thích hợp để ứng dụng Generative AI ở mức độ Workflow (AI hỗ trợ soạn nháp dựa trên input thô, con người đóng vai trò review và phê duyệt cuối cùng).

**Câu hỏi tôi muốn nhóm challenge:**
Nhóm thấy bài này có thực sự cần AI không? Liệu chỉ cần tạo một file Excel có sẵn các câu mẫu (template) rồi trợ giảng tích chọn (checklist) thì có nhanh và tiết kiệm hơn build AI không?