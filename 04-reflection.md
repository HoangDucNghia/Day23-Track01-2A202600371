# 04 - Reflection

**Họ và tên:** Hoàng Đức Nghĩa <br>
**Mã sinh viên:** 2A202600371<br>
**Ngày nộp:** 11/05/2026


---

## 1. Điều tôi học được từ việc phân tích case thật
- Khi làm Case Evidence Matrix cho case IBM Watson Health × MD Anderson Cancer Center, tôi nhận ra rằng rất nhiều dự án AI thất bại không phải vì model quá yếu, mà vì đội ngũ chỉ tập trung vào năng lực kỹ thuật thay vì giá trị thực tế trong workflow.

- Ban đầu tôi nghĩ rằng nếu một hệ thống AI có thể đọc rất nhiều dữ liệu, trả lời đúng trong demo và có accuracy cao trong lab, thì gần như chắc chắn sẽ thành công. Nhưng sau khi đọc case IBM Watson, tôi hiểu rằng: “Technical capability ≠ Product value.”

- IBM Watson có rất nhiều “ấn tượng kỹ thuật”: ingest hàng triệu papers, partnership với bệnh viện lớn, demo rất mạnh, nhưng cuối cùng vẫn thất bại vì:
+ bác sĩ không tin tưởng
+ workflow bị gián đoạn
+ recommendation không phù hợp thực tế
+ thiếu metric về adoption và clinical outcome

- Điều này làm tôi thay đổi cách nhìn về AI product: Một AI system chỉ có giá trị khi người dùng thật sự dùng nó trong công việc thật và tạo ra outcome thật.

## 2. Bài học lớn nhất từ việc so sánh Morgan Stanley và IBM Watson
- Trong file Bảng So Sánh Case Thành Công / Thất Bại, tôi thấy rõ sự khác nhau giữa đo “activity” và đo “outcome”.
**IBM Watson**
- IBM đo:
+ số lượng data
+ số partnership
+ số guideline
+ internal accuracy

- Những metric này nhìn rất impressive nhưng không trả lời được:
+ bác sĩ có dùng không?
+ có trust không?
+ bệnh nhân có tốt hơn không?

- Đây là lần đầu tiên tôi hiểu sâu khái niệm “Vanity Metrics”.

**Morgan Stanley**
- Ngược lại, Morgan Stanley đo:
+ adoption theo team
+ workflow usage
+ compliance
+ expert review

- Điều này cho thấy họ quan tâm:
+ AI có fit với workflow không?
+ user có tin AI không?
+ AI có giúp con người làm việc tốt hơn không?

- Từ đó tôi rút ra: Dashboard tốt không phải dashboard có nhiều số đẹp, mà là dashboard giúp đưa ra quyết định đúng.

## 3. Reflection khi thiết kế ROI Dashboard cho product của nhóm
- Khi làm phần Worksheet Product ROI Dashboard, tôi nhận ra thiết kế metric khó hơn tôi nghĩ rất nhiều.

- Lúc đầu tôi chọn các metric dễ đo như:
+ số lượt chat
+ DAU
+ số prompt
+ thời gian online

- Nhưng sau khi thảo luận với nhóm và đối chiếu với case study, tôi thấy các metric đó chưa chứng minh được AI có tạo giá trị hay không.

- Ví dụ:
+ chatbot có nhiều prompt chưa chắc giúp học sinh đăng ký trường
+ retention cao chưa chắc câu trả lời đúng
+ latency thấp chưa chắc user trust AI

- Vì vậy nhóm đã chuyển sang các metric gắn với workflow và outcome hơn như:
+ % completed applications
+ advisor approval rate
+ escalation rate
+ FAQ accuracy
+ reduction of staff workload

- Điều này giúp dashboard:
+ actionable hơn
+ gần business hơn
+ tránh vanity metrics

## 4. Điều tôi thấy khó nhất
- Điều khó nhất với tôi là phân biệt giữa metric “trông hay” và metric “thật sự hữu ích”.

- Ví dụ: “98% adoption” nghe rất mạnh nhưng nếu không có quality, trust, satisfaction, business outcome, thì vẫn chưa đủ.

- Tôi cũng nhận ra một metric đơn lẻ gần như luôn có blind spot, cần kết nối nhiều layer:
+ Activation
+ Engagement
+ Productivity
+ Quality
+ Trust
+ Value
thì mới hiểu đúng health của product AI.

## 5. Điều tôi sẽ áp dụng trong các project AI sau này
- Sau bài này, nếu làm AI product hoặc chatbot, tôi sẽ:
+ Thiết kế workflow trước khi train model
+ Xác định rõ AI hỗ trợ decision nào
+ Định nghĩa metric outcome ngay từ đầu
+ Luôn có trust metric và human fallback
+ Không dùng DAU/prompt count để chứng minh thành công
+ Có escalation path khi AI sai
+ Red-team dashboard để tìm vanity metrics

## 6. Reflection cá nhân
- Trước đây tôi thường nghĩ AI product chủ yếu là model, accuracy và công nghệ, nhưng sau bài này tôi hiểu rằng: AI product thực chất là bài toán workflow, trust và decision-making.

- Một model mạnh nhưng:
+ không fit workflow
+ không được tin tưởng
+ không cải thiện outcome
thì vẫn thất bại

- Ngược lại, một hệ thống AI đơn giản nhưng:
+ giải quyết đúng pain point
+ tiết kiệm thời gian
+ có human review
+ được user trust
thì có thể tạo ra giá trị thật.

=> Đây là thay đổi lớn nhất trong cách tôi nhìn về AI product development.