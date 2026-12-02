# Xử lý hồ sơ lưu trữ công chứng

Chương trình chạy trên Windows dùng để chuẩn bị hồ sơ PDF trước khi lưu trữ: đổi tên file, xóa trang trắng, ký số bằng USB Token và kiểm tra lại bộ hồ sơ sau khi ký.

Kho này chỉ chứa bản phát hành (file .exe) và hướng dẫn sử dụng, không chứa mã nguồn.

## Tải về

Vào mục [Releases](../../releases), tải file `XuLyHoSoLuuTru.exe` của phiên bản mới nhất. Chương trình đóng gói thành một file duy nhất, không cần cài Python hay thư viện nào khác.

Yêu cầu: Windows 10 hoặc 11. Để ký số cần USB Token đã cài driver của nhà cung cấp chứng thư số (chương trình đọc được cả driver 32-bit và 64-bit).

Lần đầu chạy, nếu Windows hiện "Windows protected your PC", bấm "More info" rồi "Run anyway".

## Các chức năng

Mọi tab dùng chung một danh sách file. Thêm file hoặc cả thư mục bằng nút trong khung Danh sách file, hoặc kéo thả vào cửa sổ.

1. Đổi tên file: đặt tên theo mẫu, xem trước từng trang, xoay trang. Nút "Đổi tên hàng loạt" đổi tên cả danh sách theo một quy tắc: thay chữ (ví dụ `_signed_signed` thành `_signed`), thay N ký tự đầu, cuối hoặc từ vị trí K (để trống ô thay bằng là xóa, ví dụ bỏ chữ `CC` ở đầu), thêm chữ vào đầu hoặc cuối tên. Có bảng xem trước tên mới, báo trùng tên và hoàn tác.
2. Xóa trang trắng PDF: chỉnh mức trắng và độ sáng tối thiểu, xem thống kê ngay trên trang đang mở. File không có trang trắng được giữ nguyên từng byte nên chữ ký số còn hiệu lực. File bị xóa trang thì chữ ký cũ chắc chắn hỏng; ô "Gỡ chữ ký số của file bị xóa trang" được tick sẵn để gỡ hẳn chữ ký đó, sau đó ký lại.
3. Ký số PDF: ký từng file hoặc cả danh sách bằng USB Token, đặt vị trí con dấu bằng cách kéo khung trên trang xem trước. Ô "Chữ ký số cũ trong file" cho chọn gỡ chữ ký lỗi và giữ chữ ký hợp lệ (mặc định), giữ nguyên mọi chữ ký cũ, hoặc gỡ hết rồi ký mới. Trước khi ký, chương trình cảnh báo nếu còn file chưa xóa trang trắng, vì xóa trang sau khi ký sẽ làm hỏng chữ ký. Tick "Xóa trang trắng rồi ký luôn" để làm cả hai việc trong một lượt: mỗi file được xóa trang trắng (theo thông số tab Xóa trang trắng) rồi ký ngay, bản đã ký lưu vào thư mục "Lưu vào", file tạm tự dọn, trang ký tự dồn số theo các trang đã xóa. Khi ký, chữ ký được kèm chuỗi chứng thư của tổ chức cấp (ví dụ EASYCA và Vietnam National Root CA) lấy từ token hoặc kho chứng thư Windows, để Foxit và Acrobat xác minh được người ký.
4. Kiểm tra / Gỡ chữ ký số: quét danh sách, chia từng file vào một trong sáu nhóm theo trang trắng và chữ ký số (bảng dưới), gỡ chữ ký của file lỗi, tách file chưa đạt ra thư mục khác, hoặc xuất nhật ký CSV mở bằng Excel. Bản đã gỡ chữ ký mặc định được lưu vào thư mục `Ho_so_luu` cạnh chương trình (thư mục mà tab Xóa trang trắng và tab Ký số cũng dùng) và thay luôn vào danh sách file, để xóa trang trắng và ký lại ngay. Ô "Xóa file gốc sau khi gỡ" (mặc định không tick) đưa bản gốc vào Thùng rác sau khi bản đã gỡ được kiểm tra lại. Muốn dùng lại cách làm của mình cho lần sau, bấm "Lưu cấu hình".

## Sáu nhóm hậu kiểm

Đầu tab "Kiểm tra / Gỡ chữ ký số" có bảng 2 hàng × 3 cột đếm số file của từng nhóm. Bấm vào một ô thì bảng kết quả chỉ còn file của nhóm đó.

| | Chưa ký số | Đã ký số | Ký số lỗi |
|---|---|---|---|
| **Còn trang trắng** | Xóa trang trắng rồi ký số | Xóa trang trắng rồi ký lại (chữ ký cũ sẽ hỏng) | Xóa trang trắng (gỡ chữ ký lỗi) rồi ký lại |
| **Không trang trắng** | Ký số | ĐẠT, không cần làm gì | Gỡ chữ ký lỗi rồi ký lại |

Ngoài sáu nhóm còn hai nhóm phụ: "Không đọc được" (file hỏng, mở bằng Acrobat xử lý tay) và "Chưa kiểm trang trắng" (lần quét không tick "Kiểm tra cả trang trắng"). Cột Kết luận ghi tên nhóm, cột Chi tiết bắt đầu bằng việc cần làm.

## Tách file theo nhóm ra thư mục khác

Sau khi quét, bấm "Phân loại vào thư mục". Mỗi nhóm vào một thư mục con:

| Thư mục con | Nhóm |
|---|---|
| `1_ConTrangTrang_ChuaKySo` | Còn trang trắng, chưa ký số |
| `2_ConTrangTrang_DaKySo` | Còn trang trắng, đã ký số |
| `3_ConTrangTrang_KySoLoi` | Còn trang trắng, ký số lỗi |
| `4_KhongTrangTrang_ChuaKySo` | Không trang trắng, chưa ký số |
| `5_KhongTrangTrang_DaKySo_DAT` | Không trang trắng, đã ký số (ĐẠT) |
| `6_KhongTrangTrang_KySoLoi` | Không trang trắng, ký số lỗi |
| `7_KhongDocDuoc` | File hỏng |
| `8_ChuaKiemTrangTrang` | Chưa kiểm trang trắng |

Trong hộp thoại, tick các nhóm cần tách. Nhóm ĐẠT mặc định không tách. Chọn "Sao chép" để giữ file gốc tại chỗ, hoặc "Chuyển hẳn" để đưa file ra khỏi thư mục hồ sơ: file gốc chỉ bị xóa sau khi bản sao đã được so khớp từng byte. Ô "Giữ cấu trúc thư mục con" giữ nguyên các thư mục năm, tháng bên trong. Thư mục kết quả phải nằm ngoài thư mục hồ sơ. Mỗi lần phân loại có nhật ký CSV trong thư mục kết quả.

## Kiểm tra số trống, số trùng

Nút "Số trống / trùng" ở tab "Kiểm tra / Gỡ chữ ký số" đọc số và năm trong tên file của danh sách, rồi theo từng năm kiểm từ số 1 đến số cuối. Chương trình nhận được nhiều kiểu đặt tên: `1571-2026`, `1571.2026`, `CC_2026_1571`, `CC_1571_2026`, `CC-1571-2026`, bỏ qua các đuôi `_signed`, `_no_blanks`, `_1`, ` (2)`, ` - Copy`. Kết quả gồm số trống (gộp thành khoảng, ví dụ `4, 9–11`), số trùng (mỗi số chỉ được có một file, nên bản chưa ký còn sót cạnh bản đã ký cũng tính là trùng) và file không đọc được số. Chức năng này chỉ đọc tên file nên chạy ngay, không cần Quét trước.

## Hậu kiểm bộ hồ sơ sau khi ký

Cách kiểm tra để không sót file chưa ký hoặc còn trang trắng:

1. Thêm thư mục chứa file thành phẩm vào danh sách.
2. Mở tab "Kiểm tra / Gỡ chữ ký số", tick "Kiểm tra cả trang trắng", bấm "Quét danh sách".
3. Đọc hộp tổng kết. File được tính ĐẠT khi không còn trang trắng và đã ký số hợp lệ. Nếu có file chưa đạt, hộp tổng kết liệt kê số file từng nhóm kèm việc cần làm, bảng tự lọc chỉ còn những file đó. Bấm từng ô của bảng 6 ô để xử lý lần lượt từng nhóm.
4. Xử lý xong thì quét lại cho tới khi hộp tổng kết báo tất cả đều ĐẠT.

Hộp tổng kết cũng báo file PDF trong danh sách chưa được quét, file bị sửa sau khi quét và file không phải PDF.

Trang trắng được kiểm theo thông số đang đặt ở tab Xóa trang trắng. Khi hậu kiểm, để đúng thông số đã dùng lúc xóa trang.

## Chữ ký bị coi là lỗi khi nào

Chương trình báo ký số lỗi trong các trường hợp:

1. Nội dung đã ký bị thay đổi, hoặc file bị ghi lại sau khi ký.
2. Trang bị sửa, thêm hoặc xóa sau khi ký bằng cách ghi thêm vào cuối file.
3. Chữ ký trống (ký chưa hoàn tất) hoặc dữ liệu chữ ký hỏng.
4. File bị cắt cụt.
5. Chữ ký mật mã không khớp với chứng thư đính kèm.

Thêm chữ ký mới, thêm chú thích hay dữ liệu xác thực dài hạn sau khi ký không làm thay đổi nội dung trang nên vẫn tính là hợp lệ.

Chương trình không kiểm tra chứng thư còn hạn, đã bị thu hồi hay tổ chức cấp chứng thư có được tin cậy hay không. Chữ ký mà Acrobat báo "chưa xác định" chỉ vì máy chưa tin cậy tổ chức cấp chứng thư vẫn được tính là hợp lệ. Muốn kiểm tra hiệu lực chứng thư, dùng Adobe Acrobat hoặc phần mềm của nhà cung cấp chứng thư số.

## Bản quyền và dùng thử

Bản dùng thử có 100 tác vụ. Một tác vụ là ký số thành công một file hoặc xóa trang trắng thành công một file. Mở chương trình, xem trước, đổi tên, xoay trang, kiểm tra và gỡ chữ ký không tính lượt. File xử lý lỗi, sai PIN hay bấm hủy giữa chừng cũng không mất lượt.

Hết lượt dùng thử, chương trình hiện mã máy để xin Key kích hoạt. Mục "Bản quyền" trên thanh công cụ cho xem số lượt còn lại và nhập Key.

## Lịch sử phiên bản

Xem ghi chú của từng bản ở mục [Releases](../../releases).
