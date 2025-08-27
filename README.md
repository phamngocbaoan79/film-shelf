Ứng dụng web nhỏ cho phép người dùng tìm kiếm phim trực tuyến thông qua API của OMDb (Open Movie Database), đồng thời quản lý danh sách phim đã xem. Dự án này tập trung vào việc rèn luyện React hooks (đặc biệt là useEffect & custom hooks), quản lý state, và cải thiện trải nghiệm người dùng thông qua các tính năng thực tế.

Tìm kiếm phim: nhập tên phim → ứng dụng tự động fetch dữ liệu từ OMDb API.

Xem chi tiết phim: hiển thị poster, mô tả, thời lượng, rating,...

Quản lý “Watched List”: thêm phim vào danh sách “đã xem”.

Thống kê: hiển thị tổng số phim đã xem, rating trung bình, tổng thời lượng.

Xử lý trạng thái: loading, error, khi không tìm thấy phim.

Kiến thức sử dụng:
React (Hooks): useState, useEffect, useRef, custom hooks.
OMDb API: fetch dữ liệu phim.
Conditional Rendering: loading/error/empty state.
Local State Management: quản lý danh sách phim, state UI.
