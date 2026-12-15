# Ghi chú từ một lần sản xuất thật · Chung nhịp

Chỉ trích lại quyết định và số đo. Không cần dùng lại bài nhạc, nhân vật, màu sắc hay mốc giây của phim này.

## Những gì đem sang dự án khác được

| Quan sát ở phim đã dựng | Quy tắc tái sử dụng | Cách kiểm ở phim mới |
|---|---|---|
| Hai chuyển động riêng chạm thành một điểm sáng | Đưa hai lực về một điểm chung trước khi thay đổi thang nhìn | Tắt hạt và giữ đường biên; người xem còn thấy cú chạm không? |
| Từ cận mắt lùi ra toàn thân một sinh vật lớn | Mở không gian bằng tiết lộ quan hệ, không dán thêm vật lớn vào hình | Một đặc điểm của cận cảnh phải còn nhận ra ở toàn cảnh |
| Khoảng 1:59, cổng khép, một chấm sáng chuyển thành phản chiếu khi giọng hát xuất hiện | Giảm thông tin ở đúng chỗ bản nhạc đổi cấu trúc | Phân biệt khoảng nghỉ cố ý với khung đứng do lỗi |
| Khoảng 2:10, cả mặt hồ hóa ra nằm trong đèn | Giữ tâm mắt bám, thay đổi biên khung và ngữ cảnh | Người xem kể được “ở bên trong”, không chỉ “cảnh sau là đèn” |
| 2:53,87, hình mới xuất hiện ở cú nhấn lớn | Dạy trước một quy luật, đến cao trào mới phá | Xem ba khung trước và sau sự kiện; tua ngược kiểm độ nối |
| Kết trở về giọt mực mở đầu | Bố cục có thể giống nhau, ý nghĩa thì đã khác | Đặt cạnh hai khung. Hỏi khán giả vì sao hình cũ đáng quay lại |

**Điều cần làm tốt hơn:** người duyệt thấy dạng tròn lặp hơi nhiều ở giữa và chữ nguồn nhỏ trên màn điện thoại. Với phim mới, thay hai lần xoay gần nhau bằng thay đổi không gian hoặc vật liệu khác. Dành đủ chỗ cho credit và kiểm cả bản nhẹ ở cỡ xem thật.

## Số đo, không phải lời hứa hiệu suất

- Nguồn đã dùng: [TheFatRat – Unity](https://www.newgrounds.com/audio/listen/621134), [bản FLAC tham chiếu](https://commons.wikimedia.org/wiki/File:TheFatRat_-_Unity.flac), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Giữ nguyên toàn bài, giảm âm lượng 7,2 dB rồi đồng bộ với hình. Đây là trường hợp của bản thu đã xét, không phải giấy phép mặc định cho dự án khác.
- 10.993.500 mẫu mỗi kênh ở 44.100 Hz = 249,285714 giây. 50 mục bảng nhịp phủ 7.479 khung. Tại 30 fps, hình dài 249,300 giây; chênh khoảng 14 ms so với nguồn do làm tròn lên khung cuối.
- Dựng bằng Canvas 2D, GSAP và HyperFrames, kiểm bằng FFmpeg/FFprobe. Đoạn kiểm có nhạc dài 5,4 giây, 162 khung, qua điểm biến hình, mất 7,8 giây trên lần chạy này. Tài liệu gợi ý thử 3–5 giây; mở rộng nếu cần hai phía của một điểm nối.
- Lô 1280×720: HyperFrames báo 255 giây, ba worker, dựng hình bằng phần mềm, mã hóa video bằng libx264. Đây là thời gian kết xuất, không gồm nghiên cứu, thiết kế, sửa và giao. Không dùng con số này để đoán trước thời gian của máy khác.
- Bản chính 248.403.381 byte. Giải mã đủ 7.479 khung, đối chiếu 24 cửa sổ âm với nguồn, không phát hiện dịch thời gian ở các mốc đã đo. Âm tích hợp −14,4 LUFS, đỉnh thật −2,5 dBTP. Các cờ ít chuyển động được xem từng đoạn; không mặc định lỗi chỉ vì cảnh tối.
- Bản nhẹ 20.130.057 byte, tức 19,20 MiB, **không** dưới 20.000.000 byte. Vẫn 720p/30 fps. Chi tiết vây và nét rất nhỏ mềm hơn khi chuyển động nhanh. SSIM trung bình 0,935 trên 1.496 mẫu hình, dùng để chọn điểm xem lại chứ không thay quyết định thị giác.

## Bài học về lưu công việc

Máy tạm có thể biến mất giữa hai lượt nén. Lần này có bản chính đã lưu và mã SHA-256 nên khôi phục đúng MP4, không cần chạy lại cả phim. Tuy nhiên, **bản chính không thay cho dự án chỉnh sửa được**. Phải có hai mốc lưu riêng: gói sản xuất có thể dựng lại trước khi xuất dài và tệp đã kiểm trước khi nén tiếp. Giữ hai mốc ở nơi riêng tư được phép, không cho vào kho hướng dẫn.

[Quay lại trang đầu](../README.md) · [Ví dụ không phụ thuộc phim này](one-way-ticket.md)
