## 01 - Case Evidence Matrix — cá nhân

Điền cho case bạn được giao.

| Trường                             | Trả lời    |
| ---------------------------------- | ---------- |
| Case                               | IBM Watson Health × MD Anderson Cancer Center                            |
| AI được dùng trong workflow nào?   | AI được dùng trong workflow hỗ trợ quyết định điều trị ung thư (clinical decision support). Hệ thống “Oncology Expert Advisor” dùng Watson để đọc hồ sơ bệnh án, nghiên cứu y khoa và đề xuất hướng điều trị cho bác sĩ ung thư[1]               |
| Người dùng chính là ai?            | Bác sĩ ung thư và đội ngũ lâm sàng tại MD Anderson Cancer Center.[2]   |
| Họ đo metric gì?              | - Số tiền đầu tư dự án (~62 triệu USD)  <br> - Số năm triển khai (~4–5 năm) <br> - Khả năng tích hợp với EHR/EMR <br> - Số bệnh viện pilot <br> - Số bệnh nhân thực tế được dùng hệ thống: 0 <br> - Tỷ lệ recommendation mâu thuẫn với bác sĩ (~30% trong một số báo cáo) [1]    |
| Metric đó thuộc layer nào?         | Chủ yếu thuộc: <br> - Productivity (tự động hỗ trợ bác sĩ) <br> - Quality (độ chính xác recommendation) <br> - Trust (bác sĩ có tin hệ thống không) <br> - Value (có tạo giá trị thực cho bệnh viện không)                 |
| Metric đó chứng minh được gì?      | - AI có thể xử lý lượng lớn tài liệu y khoa và đưa recommendation nhanh hơn con người. <br> - Việc không tích hợp được với EHR cho thấy AI chưa usable trong workflow thật. <br> - “0 bệnh nhân được điều trị” chứng minh dự án chưa tạo ra business value hay clinical value thực tế. [1] |
| Metric đó chưa chứng minh được gì? | - Chưa chứng minh AI cải thiện outcome bệnh nhân (survival rate, recovery rate). <br> - Chưa chứng minh bác sĩ làm việc nhanh hơn hoặc giảm workload thật sự. <br> - Chưa chứng minh ROI dương cho bệnh viện. <br> - Chưa chứng minh AI an toàn trong môi trường clinical thật. [3]     |
| Thiếu metric nào?                  | - Accuracy trên bệnh nhân thật <br> - Time saved cho bác sĩ <br> - Clinical outcome improvement <br> - Adoption rate của bác sĩ <br> - User satisfaction <br> - Error rate trong recommendation <br> - ROI sau triển khai        |
| Rủi ro lớn nhất                    | Overhype: marketing AI mạnh hơn năng lực thực tế. Ngoài ra còn có risk về integration với hệ thống bệnh viện, governance yếu, scope creep và thiếu kill criteria cho dự án. [1]          |
| Bài học cho dashboard nhóm         | Dashboard không được chỉ đo vanity metrics như “số request AI” hoặc “AI được dùng bao nhiêu lần”. Cần đo outcome thật: AI có giúp user hoàn thành task tốt hơn, nhanh hơn, chính xác hơn hay không. Ngoài ra phải có metric về trust/adoption vì nếu user không tin AI thì hệ thống vẫn fail dù model mạnh.        |


**References:**
[1]: https://www.healthcare.digital/single-post/ibm-watson-was-once-heralded-as-the-future-of-healthcare-ai-what-exactly-went-wrong?utm_source=chatgpt.com "IBM Watson Health was once the Future of Healthcare AI: What exactly went wrong?"
[2]: https://www.hbs.edu/faculty/Pages/item.aspx?num=59343&utm_source=chatgpt.com "IBM Watson at MD Anderson Cancer Center - Case - Faculty & Research - Harvard Business School"
[3]: https://www.scientificamerican.com/article/ibm-pitched-its-watson-supercomputer-as-a-revolution-in-cancer-care-its-nowhere-close/?utm_source=chatgpt.com "IBM Pitched Its Watson Supercomputer as a Revolution in Cancer Care. It's Nowhere Close | Scientific American"
