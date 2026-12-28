# Trả lời bài N4

## Bề rộng thẻ

- 390 px: vùng nội dung của `.tour-list` rộng `358 px`, thẻ rộng `358 px` (1 thẻ/dòng).
- 768 px: vùng nội dung rộng `736 px`, thẻ rộng `(736 px - 1rem)` chia cho 2, tương đương `360 px` (2 thẻ/dòng). CSS dùng cơ sở `48.9%` để tương đương cách trừ khoảng cách gap.
- 1024 px: vùng nội dung rộng `992 px`, thẻ rộng `(992 px - 3rem)` chia cho 4, tương đương `236 px` (4 thẻ/dòng). CSS dùng cơ sở `23.7%`.
- 1280 px: vùng nội dung rộng `1248 px`, thẻ rộng `(1248 px - 3rem)` chia cho 4, tương đương `300 px` (4 thẻ/dòng). CSS dùng cơ sở `23.7%` và các thẻ co giãn để lấp đầy dòng.

## Thử `flex-basis: 50%` ở khối 768 px

Nếu đặt `flex-basis: 50%` ở khối 768 px, mỗi thẻ có cơ sở `368 px` trong vùng rộng `736 px`. Khi thêm `gap: 1rem` (`16 px`) của hai thẻ, tổng bề rộng cần là `368 px + 368 px + 16 px = 752 px`, lớn hơn vùng nội dung `736 px`. Vì vậy chỉ có 1 thẻ vừa trên mỗi dòng, thay vì 2 thẻ.