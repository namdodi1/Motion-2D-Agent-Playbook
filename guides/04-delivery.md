# 04 · Kiểm tệp thật, sửa lỗi và bàn giao

**Đối tượng kiểm là chính MP4 sẽ gửi.** Một lần xem trong trình dựng không đủ. Dùng [phiếu nghiệm thu](../templates/review.md). Các lệnh minh họa chạy trong thư mục phim riêng; thay tên bằng bản cần kiểm.

## Kiểm tra kỹ thuật tối thiểu

```text
ffprobe -v error -show_streams -show_format -of json master-v01.mp4
ffprobe -v error -select_streams v:0 -count_frames -show_entries stream=nb_read_frames -of default=nw=1 master-v01.mp4
ffmpeg -nostdin -v error -xerror -i master-v01.mp4 -map 0:v:0 -map 0:a:0 -f null -
ffmpeg -nostdin -hide_banner -nostats -i master-v01.mp4 -vn -af ebur128=peak=true -f null -
```

Với phim chủ ý không âm, bỏ phần chọn luồng âm và bước đo tiếng. Lệnh đầu xem thông tin tệp, lệnh thứ hai đếm số khung hình thực sự đọc được (`nb_read_frames` phải bằng N), lệnh thứ ba giải mã các luồng đã chọn và dừng khi gặp lỗi, lệnh cuối đo mức âm. Không dùng mỗi số khung ghi trong metadata để thay phép đếm.

| Mục | Đối chiếu | Khi nào bác giao |
|---|---|---|
| Hình | Kích thước, chiều xoay, fps, số khung, màu, dấu thời gian lúc phát | Sai thông số đã duyệt, lỗi giải mã, mất khung, lỗi nối |
| Âm | Đúng bản phối, đủ đầu và đuôi, số kênh, tần số, mức đỉnh | Mất âm, sai bài, lệch nhạc có thể nhận biết, vỡ tiếng |
| Chữ | Dấu tiếng Việt, độ tương phản, lề, thời gian đọc ở cỡ nhỏ | Sai chữ, che mất nghĩa, credit thiếu hoặc không thể đọc |
| Quyền | Nguồn, giấy phép, thay đổi, phạm vi được chia sẻ | Không có căn cứ dùng hoặc gửi đến đúng người |
| Tệp | Dung lượng tính theo byte, mã kiểm, phát từ đầu, tua và mở lại | Vượt trần, gửi nhầm bản, tệp hỏng, sai nơi nhận |

Với phim nhạc 30 fps, một khung dài xấp xỉ 33,33 ms. Kiểm phần bắt đầu hai luồng và thời lượng so với chủ đích. Với bản toàn bài, chênh quá một khung phải giải thích trước khi giao. Phần đuôi đệm của AAC không tự chứng minh có lệch nhạc.

## Kiểm nhịp và mức âm

1. Nghe trọn bản xuất. Nghe riêng đoạn yên, đoạn nhiều trống và lúc chuyển sang giọng hát, bằng tai nghe và loa nhỏ nếu có. Không tuyên bố kiểm trên điện thoại thật nếu chỉ thu nhỏ khung hoặc mô phỏng.
2. Đo các cửa sổ đầu, giữa, cuối và từng thay đổi lớn. Với nhạc không đổi tốc, giải mã nguồn và đầu ra về mono cùng tần số, chuẩn hóa mức, so tương quan trên cửa sổ 0,5–1 giây trong khoảng dịch ±40 ms. Tính cả điểm cắt nguồn nếu có. Chọn vùng có dấu nhấn rõ, tránh chỉ dùng nốt ngân đều. Điểm tốt nhất ở biên cần mở rộng phạm vi tìm. Sai lệch toàn bài tăng theo thời gian thường khác nguyên nhân với lệch cố định.
3. Nếu kết quả kém ở âm cuối rất nhỏ, kiểm mức tín hiệu và nghe trước khi sửa. Nếu nhạc được biên tập, so với bản phối đã khóa thay vì tệp trước biên tập. Kiểm âm trùng mốc **không** chứng minh động tác đúng nốt: xem cặp hình và âm quanh từng điểm chạm.
4. Theo chuẩn bất kỳ mà kênh phát yêu cầu. Nếu chưa có, có thể thử khoảng −14 LUFS tích hợp và chừa biên đỉnh thật khoảng −2 dBTP với nhạc mạnh. Đo lại sau mã hóa. Không kéo đoạn lặng lên hoặc ép động học chỉ để chạm con số.

## Duyệt không tiết lộ kịch bản

Áp dụng ngay ở vòng thử, sau đó với đúng bản giao. Trong phạm vi được phép, cho một người hoặc agent chưa biết kế hoạch xem bản có tiếng. Nếu agent đã nhận lịch sử có kịch bản, họ không còn là người xem mới. Không gửi tên cảnh gợi ý, bảng nhịp hay đáp án. Lượt đầu phát **cả hình và tiếng ở 1×**, chưa dừng để giải thích. Hỏi theo thứ tự:

1. Bạn thấy ai hoặc vật gì làm gì? Điều gì thay đổi vì hành động đó?
2. Tại giây nào bạn thấy hình đến sớm, trễ, nhẹ quá hoặc còn chạy sau khi nhạc đã rút? Bạn nghe tiếng gì ở đó?
3. Đoạn nào bắt đầu lặp, mất điểm nhìn hoặc chỉ còn nhớ hiệu ứng? Nếu bỏ một lần chuyển cảnh thì bỏ lần nào?

Sau khi ghi câu trả lời mới mở bảng nhịp, nghe lại rồi soi khung. Thử hai bản cùng âm lượng, cùng đoạn nhạc, chỉ thay một yếu tố. Đề nghị người duyệt mô tả khác biệt trước khi tiết lộ bản sửa.

| Quan sát | Sửa một nguyên nhân | Thử lại |
|---|---|---|
| Âm không trôi, cú chạm vẫn muộn | Tách khung bắt đầu lấy đà khỏi khung va chạm. Dời tư thế, không dịch cả bài. | Nghe và xem lại cả câu ở 1×, so cảm giác trước và sau. |
| Bám đều kick nhưng hụt bass | Cho khối chính chịu lực trong cả nốt ngân, nhả khi bass dứt; để cú gõ cho chi tiết phụ. | Đối chiếu một chỗ bass vắng và một chỗ bass vào lệch trống. |
| Chỉ nhớ cú bay hoặc một biểu tượng | Cắt thử hiệu ứng, cho chủ thể tự làm thay đổi không gian; bỏ lần lặp không có hệ quả. | Xem không tiếng rồi xem lại có tiếng. Người mới có kể được hành động và kết quả không? |

Ghi phiên bản, mốc, cách xem và phần bỏ sót vào [phiếu kiểm](../templates/review.md). Xem chuỗi ảnh và nghe riêng **không phải** phát đồng thời. Nếu chỉ mở được một phần, giới hạn kết luận trong phần đó. Ghi rõ tự kiểm hay người đã biết kịch bản kiểm. Không phát được thì để mục đó là “chưa kiểm”. Giải mã đủ, waveform giống nhau và lệch PCM 0 ms chỉ cho biết tín hiệu nằm đúng thời điểm; chúng không xác nhận lực, pha hoặc câu hình hợp bài.

**Cửa kiểm bắt buộc với phim có âm:** ít nhất một người duyệt xác nhận đã thực sự thấy hình và nghe tiếng đồng thời ở 1×. Kiểm các câu nhạc đối lập, mối nối có đủ hai đầu và bản giao cuối. Ghi tệp/phiên bản, dải giây đã xem, điều nghe được, điều hình làm không hợp và lần thử lại. Nếu công cụ bỏ âm, chỉ đọc chuỗi ảnh, chạy trình phát không có người xem hoặc chỉ đo PCM: ghi **CHƯA KIỂM (NOT TESTED)** cho mục đồng thời, gửi đoạn thử cho người có thể phát thật nếu được phép; không ký duyệt master. Phim chủ ý câm không có cửa đồng bộ âm, nhưng vẫn cần xem chuyển động 1×.

## Kiểm hình và chớp sáng

- Xem một lượt không dừng. Tạo bảng hình ở mở, giữa, kết từng cảnh, cộng ba khung trước và sau từng nối. So phiên bản nén với bản chính tại cảnh tối, chi tiết rung, cú máy nhanh và chữ nhỏ.
- Quét toàn bộ khung giải mã. Đánh dấu vùng gần đen, gần trắng, rất ít tương phản, khung lặp và nơi độ sáng thay đổi đột ngột. Xem lại cả hai phía mỗi mốc: một điểm sáng cố ý trong khoảng nghỉ khác với trình dựng đứng hình. Ghi lý do chấp nhận từng nhóm.
- Tránh chớp toàn màn hình. Đánh dấu các cặp thay đổi sáng rồi tối, hoặc đỏ bão hòa rồi trở lại, trong cửa sổ trượt một giây. **Không đếm hai chiều của cùng một chớp thành hai chớp.** Cách bảo thủ là loại chuỗi hơn ba chớp trong một giây, kể cả khi chúng nằm hai bên đường cắt. Nếu còn nghi ngờ, bỏ đảo màu, thu vùng sáng hoặc thay bằng chuyển hình liên tục rồi kiểm lại. Soát tự động đơn giản không phải chứng nhận an toàn. Xem [WCAG 2.3.1](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html).

## Nếu phải gửi tệp nhỏ

Giữ bản chính riêng. Xác nhận người nhận dùng **MB** (1.000.000 byte) hay **MiB** (1.048.576 byte). Nếu chưa rõ, chọn ngưỡng nhỏ hơn.

1. Lấy trần byte nhân 8, chia giây, chia 1.000 để có kbit/s tổng. Chừa khoảng 3–6% cho dao động và vỏ MP4, trừ phần âm. Với trần 20 MiB và 249,3 giây: khoảng 673 kbit/s trước dự phòng; sau khi chừa 5% và cấp 100 kbit/s cho âm còn khoảng 539 kbit/s hình.
2. Dùng H.264, yuv420p, hai lượt với cùng lọc, kích thước, fps và nhật ký của **đúng** phiên. Lượt một đo hình, lượt hai ghép AAC-LC stereo, ưu tiên PCM đã duyệt nếu còn. Bật faststart. Không kéo dài hay cắt nhạc để đạt trần. Đặt tên đầu ra mới.
3. Đo lại số byte. Xem ở cỡ phát thật. Nếu vân nhỏ tan mất, thử giảm họa tiết nền trước khi giảm độ phân giải; nếu buộc đổi thông số đã cam kết, xin lựa chọn thay vì âm thầm đổi. SSIM chỉ có ý nghĩa khi căn cùng khung, cùng kích thước; không thay thế mắt người.
4. Chạy lại toàn bộ kiểm tra trên **bản nhẹ**, gồm credit. Lưu tệp đã xác minh, lấy ID hoặc vị trí thật và báo rõ đánh đổi. Đừng gửi tệp ZIP thay cho phim xem được.

Nguồn: [FFprobe](https://ffmpeg.org/ffprobe.html), [tùy chọn FFmpeg](https://ffmpeg.org/ffmpeg.html), [bộ lọc ebur128 và SSIM](https://ffmpeg.org/ffmpeg-filters.html).

[Phiếu nghiệm thu](../templates/review.md) · [Về quy trình](../AGENTS.md)
