# Trả lời S05-N3

## Quy tắc 1

- **Bộ chọn:** `h1, h2`
- **Số phần tử khớp:** 4 phần tử (1 thẻ `h1` và 3 thẻ `h2`).
- **Lý do không dùng bộ chọn rộng hơn:** Chỉ cần định dạng các tiêu đề `h1` và `h2`; không dùng bộ chọn rộng hơn như `*` vì sẽ ảnh hưởng đến những phần tử khác trên trang.

## Quy tắc 2

- **Bộ chọn:** `.schedule > li`
- **Số phần tử khớp:** 4 phần tử `li` cấp 1 trong danh sách lịch thi đấu.
- **Lý do không dùng bộ chọn rộng hơn:** Không dùng `.schedule li` vì bộ chọn hậu duệ này còn khớp cả các mục trận đấu cấp 2, trong khi chỉ mốc giờ cần in đậm và có màu xanh.

## Quy tắc 3

- **Bộ chọn:** `.schedule > li > ul > li`
- **Số phần tử khớp:** 4 phần tử `li` cấp 2 trong danh sách lịch thi đấu.
- **Lý do không dùng bộ chọn rộng hơn:** Không dùng `ul li` hoặc `.schedule li` vì có thể chọn cả các mục cấp 1 hoặc những danh sách khác; bộ chọn con trực tiếp giới hạn đúng các trận cấp 2 của lịch.

## Kiểm tra kết quả Computed

- "7 giờ 30: Kéo co": `font-weight: 700`, `color: rgb(27, 79, 114)`.
- "Tổ 1 gặp Tổ 2": `font-weight: 400`, `color: rgb(61, 61, 61)`.
- "Đội nhất kéo co...": `font-weight: 400`, `color: rgb(0, 0, 0)`.

Hai danh sách Giải thưởng và Lưu ý không được chọn bởi các bộ chọn `.schedule`, nên giữ nguyên định dạng mặc định.
