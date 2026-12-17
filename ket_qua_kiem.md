# Phiếu ghi kết quả kiểm

Họ tên: Lương Thanh Thư
Lớp: HCM_K26_CNTT2
Ngày kiểm: 17/12/2026
Trình duyệt và phiên bản: Google Chrome 159.0.8154.59 (64 bit)

Ghi điều bạn đọc được trên máy của mình, không chép từ tài liệu hướng dẫn.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | 65/65 (đạt 65 trên 65) |
| Trình kiểm W3C: số lỗi, số cảnh báo | 0 lỗi, 0 cảnh báo |
| Gửi thử 1, để trống mọi ô: con trỏ dừng ở ô nào | Con trỏ dừng ở ô Họ tên, báo “Vui lòng điền vào trường này.” |
| Gửi thử 2, mật khẩu gõ 7 ký tự: con trỏ dừng ở ô nào | Con trỏ dừng ở ô Mật khẩu, báo “Hãy kéo dài văn bản này thành 8 ký tự trở lên (bạn hiện đang sử dụng 7 ký tự).” |
| Gửi thử 3, điền đủ và đúng: thanh địa chỉ hiện gì sau khi bấm | Thanh địa chỉ hiện C:/dat-mua, không chứa dữ liệu nào (trang báo không tìm thấy tệp / ERR_FILE_NOT_FOUND) |
| Gửi thử 4, đổi tạm `post` thành `get` rồi gửi như lần 3: thanh địa chỉ hiện gì, mật khẩu có nằm trên đó không | Thanh địa chỉ hiện dữ liệu dạng query (ví dụ C:/dat-mua?ho_ten=Lê+Minh+Thư&email=minhthu%40example.com&...), dữ liệu form bị lộ trên địa chỉ và có mật khẩu (đã đổi lại method="post" và lưu) |
| Ngăn Accessibility: số vùng và tên vai trò từng vùng | 5 vùng: header (banner), nav (navigation), main (main), aside (complementary), footer (contentinfo) |
| Ngăn Accessibility: tên của ô mật khẩu | Name: "Mật khẩu" (từ label có thuộc tính for=) |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | 390 px: không cuộn ngang; 1280 px: không cuộn ngang |

Một điều tôi phải sửa sau khi kiểm (nếu có): Đổi lại thuộc tính method của form từ "get" về "post" và lưu file index.html sau khi làm Gửi thử lần 4.