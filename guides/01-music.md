# 01 · Lấy nhạc làm đồng hồ

**Đầu ra:** một tệp âm đã xác minh, một [bảng nhịp](../templates/cue-sheet.md) phủ hết thời lượng, và một quy ước chuyển âm thành hình.

## 1. Xác định quyền của đúng bản thu

- Lần về nghệ sĩ, hãng, thư viện có điều khoản rõ hoặc thỏa thuận người dùng đã cung cấp. So tên bản phối, người biểu diễn, thời lượng và phiên bản. Một bản hòa âm mới có thể mang điều kiện khác bản gốc.
- Ghi nguồn bản ghi, trang cấp phép, ngày đối chiếu, phạm vi đồng bộ nhạc với hình, quyền biên tập, mục đích thương mại nếu có, kênh phát và yêu cầu ghi công. Xét cả tác phẩm lẫn bản thu. Không lấy âm thanh từ luồng xem khi chưa được phép.
- Quyền nghe hoặc tải không tự cấp quyền ghép vào phim. “Royalty-free” không đồng nghĩa mọi cách dùng đều miễn phí. Ví dụ, [điều 1(a) của CC BY 3.0](https://creativecommons.org/licenses/by/3.0/legalcode) xếp việc ghép nhạc theo thời gian với hình động vào dạng chuyển thể. Đọc đúng giấy phép áp dụng; không áp kết luận của một bài cho cả nghệ sĩ.
- Nếu chưa đủ căn cứ, tiếp tục dựng khối bằng đồng hồ tạm. Đừng dùng bản thu đó cho bản xuất cuối. Nếu người dùng chọn đích danh một bài, không lặng lẽ đổi bài.

Ghi credit ngay khi chốt: **[Tên] · [tác giả/đơn vị được yêu cầu] · [nguồn] · [giấy phép + đường dẫn] · [đã làm gì với nhạc]**. Giữ thông báo bản quyền và các điều kiện bổ sung nếu có. Chuẩn bị cả credit đọc được trên hình và bản đầy đủ có liên kết trong phần mô tả khi kênh cho phép.

## 2. Trước khi chọn hình tượng, xác định mình đang nghe gì

Tách ba lớp trong [phiếu giao việc](../templates/brief.md). Đối chiếu thông tin phát hành, ghi công hoặc tư liệu của tác giả. Lưu nguồn cho từng nhận định; chỗ nào chưa xác minh thì để mở.

1. **Tác phẩm gốc:** ra đời trong bối cảnh nào, có lời hay không? Điều gì có căn cứ từ chính tác phẩm?
2. **Bản phối đang dùng:** ai viết lời, phối, hát? Nghe đúng phiên bản. Tóm mỗi đoạn bằng lời của mình: ai đang nói, muốn gì, điều gì đổi khi câu ấy trở lại? Đối chiếu ngôn ngữ gốc nếu bản dịch làm thay đổi nghĩa. Với nhạc không lời, ghi câu nhạc nào hỏi, đáp hay ngắt thay vì gán lời.
3. **Các cách diễn giải:** tách hình ảnh trong MV hoặc video của người hâm mộ khỏi dữ kiện trên. Một hình tượng nổi tiếng của video ra sau chưa chắc có trong lời. Ghi rõ đâu là cách đọc do mình đề xuất.

## 3. Nghe ba lượt, đánh dấu ba loại sự kiện

| Lượt | Nghe gì | Ghi kết quả |
|---|---|---|
| Không nhìn dạng sóng | Lúc muốn nín thở, mở rộng, đổi hướng, lắng lại | 4–8 mốc cảm xúc, chưa gán hiệu ứng |
| Theo câu nhạc | Phách đầu, nốt lấy đà, trống và bass có đi cùng nhau không, chỗ ngắt, vào giọng | Mốc theo giây, tempo từng khúc, độ chắc của mốc |
| So với hình | Cú chạm, đổi vật liệu, lộ không gian, dư âm | Khung *chạm* và khoảng đón trước, không chỉ khung bắt đầu chuyển động |

Giữ nguyên bản gốc. Tạo bản làm việc PCM nếu cần; tính thời lượng theo số mẫu giải mã trên **mỗi kênh** chia tần số lấy mẫu. Đặt tên và lưu dấu vân tay của nguồn. Đo lại sau khi đổi định dạng, đặc biệt phần đầu có độ trễ mã hóa và phần đuôi nhỏ dần.

## 4. Chuyển giây thành khung mà không tích lũy sai số

Dùng khung đánh số từ 0, khoảng **[vào, ra)**. Khung ra không thuộc cảnh hiện tại, là khung đầu cảnh sau. Chọn cùng một quy tắc trên toàn phim.

- Với lưới đều, thời điểm phách thứ `b` là `t₀ + b × 60/BPM`. `t₀` là vị trí phách đánh số 0 nghe được, không nhất thiết đầu file. Ghi đơn vị phách và nhịp, ví dụ nốt đen, 4/4.
- Nếu trích đoạn nhạc ở tốc độ 1×, đổi mốc nguồn sang thời gian phim **trước** khi tính khung: `t_phim = t_nguồn − vị_trí_cắt_đầu + thời_điểm_nhạc_vào_phim`. Ví dụ cắt từ giây 30, cho nhạc vào ở giây 2: âm tại 33,5 của nguồn sẽ rơi ở 5,5 của phim, tức F165 khi chạy 30 fps. Tính riêng từng đoạn nếu bản phối có nhiều vết cắt.
- Với một điểm chạm mong muốn ở `t` giây, khung gần nhất là `floor(t × fps + 0,5)`. Nếu không được phép xuất hiện sớm, dùng `ceil(t × fps)`. Với fps phân số, giữ dạng hữu tỉ đến lượt làm tròn cuối.
- Nếu cần giữ hết bài, tổng khung `N = ceil(số mẫu × fps / tần số mẫu)`. Nếu phim có đuôi chủ ý khác nhạc, tính N từ thời lượng phim đã chốt và ghi riêng xử lý đuôi. Nếu điểm chạm cuối làm tròn thành F=N, nó nằm ngoài phim. Chuyển tư thế về khung hợp lệ hoặc cho thêm đuôi có chủ đích khi được phép, rồi tính lại N. Mọi điểm trong bài tính từ gốc thời gian, **không cộng dồn độ dài từng phách làm tròn**.
- Với đàn chơi tự do hoặc đổi tốc, đánh dấu trực tiếp từng điểm neo. Nội suy giữa hai neo chỉ khi đã nghe kiểm. Nếu đầu khớp mà cuối trôi, xem lại phiên bản bài, BPM và đồng hồ khung. Nếu lệch đều toàn bài, xem lại offset.
- Rà soát: hàng đầu vào 0; hàng cuối ra N; từng hàng ra > vào; ra trước = vào sau; tổng độ dài = N. Chuyển cảnh chồng lớp phải có một người sở hữu, không cộng thời lượng hai lần.

**Ví dụ số:** đoạn 105 BPM, phách 0 ở 1/7 giây. Phách 304 ở 173,857143 giây; tại 30 fps chọn khung 5.216 (173,866667 giây). Nếu cứ cộng 17 khung mỗi phách thì sẽ trôi khoảng 43 khung. Hãy khởi động động tác từ trước để đỉnh đến đúng khung đó.

## 5. Chia nhạc thành các nhiệm vụ khác nhau

| Thành phần nghe | Điều khiển | Tránh |
|---|---|---|
| Cấu trúc cả câu | Thay môi trường, bố cục, tỉ lệ thế giới | Đổi cảnh vô cớ ở mỗi phách |
| Kick (trống cái) | Chân chạm đất, vật nảy hoặc đổi trọng tâm | Phóng to cả khung liên tục |
| Snare và phách chia | Bật nếp gấp, đổi hướng nét phụ, nhịp bước nhỏ | Cắt cảnh theo mọi tiếng gõ |
| Dòng bass | Tạo sức kéo lúc nốt vào, giữ độ cong khi ngân, trả lực khi dứt | Dùng cùng một cú giật cho cả kick và bass |
| Giai điệu và giọng | Hướng nhìn, quỹ đạo chính, nhịp chữ | Chữ tranh sự chú ý với giọng hát |
| Dải cao | Lóe tại một cạnh, đuôi nét hoặc bụi nhỏ | Nhấp nháy toàn màn hình |
| Khoảng nghỉ | Giảm nhiễu, dừng một đích chuyển động | Hiểu nhầm là khoảng trống phải lấp |

**Nghe chỗ các lớp rời nhau.** Tìm một câu có kick đều nhưng bass vào sau, trượt nốt, kéo dài hoặc hụt đi. Gõ theo trống một lượt; nghe lại và ngân theo bass một lượt. Ghi riêng mốc vào, đổi và dứt của bass bên cạnh mốc kick, snare và phách chia nghe rõ. Đánh dấu chỗ chưa chắc; không tự điền nốt ở mỗi phách. Chọn lớp dẫn cho từng hành động. Nếu bass tắt mà cú nảy vẫn giữ nguyên, thử bỏ cú nảy và để vật mất sức căng. So hai cách ở 1× với bản phối đầy đủ.

Có thể đo năng lượng theo cửa sổ 10–20 ms, lọc thành vài dải và làm mượt với thời gian tăng nhanh hơn thời gian rơi. Thử tăng 20–40 ms, hạ 80–180 ms rồi điều chỉnh bằng mắt. Giới hạn biên độ theo từng đoạn để tín hiệu nền không làm vật thể rung và đoạn to không chạm trần liên tục. Đây là tín hiệu phụ, không phải tách nhạc cụ. Cú biến đổi quan trọng do người dựng đặt mốc sau khi nghe.

**Phép thử:** tắt mọi phản ứng tự động. Nếu hành động chính biến mất, dựng lại các tư thế và mốc chạm bằng tay trước khi bật chúng trở lại.

[Tiếp: Đạo diễn hình và chuyển động](02-direction.md) · [Trở về quy trình](../AGENTS.md)
