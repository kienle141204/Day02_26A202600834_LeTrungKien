# Phase 1 — Individual Scan: tìm 5+ problems

## Bảng scan

| # | Lăng kính | Problem quan sát được | Ai đang đau? | Dấu hiệu thật |
|---|---|---|---|---|
| 1 | Lặp lại | Deadline học và deadline công việc nằm ở hai nơi khác nhau — mỗi sáng phải mở cả hai để biết hôm nay cần làm gì | Tôi | Mỗi ngày; mất 10–15 phút gom lại; đã miss deadline vì quên check một phía |
| 2 | Tốn thời gian | Trước kỳ thi chỉ có 1–2 tối để ôn vì ban ngày đi làm, không biết ưu tiên phần nào | Tôi | Mỗi kỳ thi; hay bị điểm thấp ở phần không ngờ tới dù đã ôn |
| 3 | Tốn thời gian | Switch context từ học sang làm (hoặc ngược lại): mất 15–20 phút mới vào guồng được | Tôi | Xảy ra 1–2 lần/ngày; block đầu tiên sau khi chuyển luôn kém hiệu quả |
| 4 | AI có thể tốt hơn | Có 15–30 phút rảnh rải rác trong ngày nhưng không có cách tiện để tự kiểm tra kiến thức | Tôi | Mỗi ngày; thời gian này đang bị lãng phí vì không có công cụ phù hợp |
| 5 | Lặp lại | Cuối tuần phải plan lại lịch học và lịch làm cho tuần mới — hay bị lệch, dồn vào một phía và bỏ bê phía kia | Tôi | Mỗi tuần; nhiều tuần kết thúc với cảm giác xong việc nhưng trễ bài |
| 6 | Tốn thời gian | Ôn lại kiến thức cũ trước khi học phần mới: không nhớ nền tảng, phải mở lại slide từ mấy tuần trước | Tôi | Xảy ra trước mỗi buổi học mới; mất 20–30 phút tìm và đọc lại |
| 7 | Pain từ người khác | Bạn nhóm hỏi tiến độ bài tập nhóm — tôi bận việc làm nên hay trả lời muộn, làm chậm cả nhóm | Tôi và nhóm | Gần mỗi project nhóm; tôi thường là người phản hồi muộn nhất |
| 8 | AI có thể tốt hơn | Tóm tắt nhanh slide dài trước buổi học để không bị lost khi thầy giảng | Tôi | Slide thường 50–80 trang; không có thời gian đọc trước vì ban ngày đi làm |
| 9 | Lặp lại | Viết báo cáo tiến độ cho cả trường lẫn công ty mỗi tuần — hai format khác nhau nhưng nội dung một phần giống nhau | Tôi | Mỗi tuần; mất 30–45 phút; hay viết trùng ý nhưng vẫn phải format lại từ đầu |
| 10 | Tốn thời gian | Chuẩn bị câu hỏi trước buổi meeting công việc sau giờ học: không có thời gian đọc lại context, vào họp không nắm tình hình | Tôi | 1–2 buổi/tuần; hay phải hỏi lại đồng nghiệp sau họp |

---

# Phase 2 — Top 3 Problem Cards + Draft Workflow

## Chọn top 3

| Rank | Problem | Vì sao chọn | Điều còn chưa chắc |
|---|---|---|---|
| 1 | Deadline học và deadline công việc rải ở hai nơi (#1) | Xảy ra mỗi ngày, metric rõ, nhiều người cùng cảnh | Tool mỗi người khác nhau — giải pháp có general không? |
| 2 | Tự kiểm tra kiến thức lúc rảnh ngắn (#4) | AI fit rõ, có thời gian thật đang bị lãng phí | "Hiểu đúng" khó đo khách quan |
| 3 | Ôn thi khi chỉ có 1–2 tối (#2) | Impact lớn, xảy ra định kỳ, có thể đo bằng điểm | Phụ thuộc nhiều vào môn và cách ra đề |

---

## Problem Card #1 — Deadline từ hai nguồn không cùng một chỗ

**Problem 1 câu:**
Mỗi sáng tôi phải mở LMS trường và tool công việc riêng để biết hôm nay cần làm gì, và vẫn hay miss deadline vì hai phía không nằm cùng một chỗ.

**Actor:** Tôi — sinh viên đi làm thêm / thực tập.

**Thời điểm / bối cảnh:** Mỗi sáng và mỗi khi cần quyết định ưu tiên.

**Current workflow:**
```
1. Mở LMS — kiểm tra bài tập, deadline nộp
2. Mở Jira / Notion / email — kiểm tra task công việc
3. Mở Calendar — xem lịch học, lịch họp
4. Tổng hợp thủ công trong đầu
5. Quyết định làm gì trước
```

**Bottleneck:** Bước 4 — phải tự gom và ưu tiên bằng tay; dễ bỏ sót deadline ở tab không mở thường xuyên.

**Impact:** 10–15 phút/ngày; đã miss deadline vì quên check một phía.

**Success metric:** Có danh sách việc cần làm hôm nay trong dưới 3 phút; số lần miss deadline = 0.

**Non-AI alternative:** Dồn hết vào một Notion cập nhật thủ công — giải được nhưng tốn công maintain.

**AI hypothesis:** AI tổng hợp từ các nguồn và trả về danh sách ưu tiên theo ngày. Tôi chỉ review và điều chỉnh.

**Quick gut:** Workflow.

### Draft current workflow
![1](./1.png)
### Draft future workflow
![1a](./1a.png)


## Problem Card #2 — Tự kiểm tra kiến thức lúc rảnh ngắn

**Problem 1 câu:**
Tôi có 15–30 phút rảnh rải rác mỗi ngày nhưng không có cách nào tiện để ôn chủ động, nên thời gian đó bị lãng phí.

**Actor:** Tôi — sinh viên có lịch học và làm xen kẽ, thời gian tập trung bị phân mảnh.

**Thời điểm / bối cảnh:** Di chuyển, chờ đợi, giờ nghỉ trưa.

**Current workflow:**
```
1. Có 15–20 phút rảnh
2. Không biết ôn gì / không có công cụ phù hợp
3. Lướt mạng hoặc bỏ qua
```

**Bottleneck:** Bước 2 — không có công cụ hỗ trợ active recall nhanh, không cần chuẩn bị trước.

**Impact:** 15–30 phút/ngày bị lãng phí; kiến thức không ôn đều, đến thi mới dồn.

**Success metric:** Dùng được ít nhất 50% thời gian rảnh để ôn chủ động; sau 2 tuần trả lời được câu hỏi về bài đã học mà không cần mở lại tài liệu.

**Non-AI alternative:** Anki — hiệu quả nhưng tốn công tạo card, hay bỏ cuộc ở bước setup.

**AI hypothesis:** Paste đoạn tài liệu, AI sinh 3–5 câu hỏi kiểm tra nhanh. Tôi trả lời, AI phản hồi đúng/sai + giải thích ngắn.

**Quick gut:** Workflow.

### Draft current workflow

![2](./2.png)

### Draft future workflow

![2a](./2a.png)

## Problem Card #3 — Ôn thi khi chỉ có 1–2 tối

**Problem 1 câu:**
Trước kỳ thi tôi chỉ có 1–2 tối để ôn vì ban ngày đi làm, nhưng không biết ưu tiên phần nào trong tài liệu dài, dẫn đến ôn dàn trải và hay bị điểm thấp ở phần không ngờ tới.

**Actor:** Tôi — sinh viên lịch làm dày vào cuối kỳ.

**Thời điểm / bối cảnh:** 3–5 ngày trước kỳ thi.

**Current workflow:**
```
1. Tải slide / tài liệu về
2. Đọc lại từ đầu đến cuối
3. Highlight những gì có vẻ quan trọng
4. Thi
```

**Bottleneck:** Bước 2–3 — không có chiến lược, không biết phần nào trọng tâm, không biết mình yếu chỗ nào.

**Impact:** Ôn sai trọng tâm, điểm thấp ở phần không chuẩn bị dù đã bỏ thời gian ôn.

**Success metric:** Trong 2 tiếng xác định được 5–7 điểm trọng tâm và biết mình yếu nhất ở đâu để tập trung.

**Non-AI alternative:** Tìm đề cũ, hỏi bạn — không phải lúc nào cũng có, mất thêm thời gian.

**AI hypothesis:** Paste tài liệu vào AI, yêu cầu tóm trọng tâm + ra 10 câu luyện. Làm thử để biết mình yếu chỗ nào, rồi tập trung ôn chỗ đó.

**Quick gut:** Workflow.

### Draft current workflow

![3](./3.png)

### Draft future workflow

![3](./3a.png)

<!-- ## Card tôi muốn pitch nhất

```
Problem Card #1 — Deadline từ hai nguồn không cùng một chỗ
```

Vì sao:
```
Xảy ra mỗi ngày, pain rõ, metric đo được. Nhiều bạn vừa học vừa làm đều gặp, dễ validate và dễ đồng cảm khi pitch.
```

Câu hỏi tôi muốn nhóm challenge:
```
Nếu mỗi người dùng tool khác nhau, giải pháp này có còn khả thi không? Hay chỉ work khi đã dùng tool có thể kết nối tự động?
``` -->