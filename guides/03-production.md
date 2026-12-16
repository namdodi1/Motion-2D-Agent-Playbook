# 03 · Từ khung mẫu đến MP4 bằng HyperFrames

**Phạm vi:** hướng dẫn bằng chữ cho dự án sản xuất riêng. Các lệnh dưới đây là ví dụ cho agent đã có quyền thao tác ở dự án đó. Kho cẩm nang này không có cảnh phim để chạy. Không cài, tạo hay render vào chính kho tài liệu.

## Chốt môi trường

Một tổ hợp đã xuất phim hoàn chỉnh: **Node.js 24.24.0, HyperFrames CLI 0.10.44, GSAP 3.15.1, Chrome Headless Shell 158.0.8127.107, FFmpeg/FFprobe 7.1.6**. Đây là mốc tái lập, không khẳng định mới nhất. Chỉ dùng bản trình duyệt tương thích còn an toàn trong môi trường của bạn. Ghi lại thay đổi phiên bản và thử lại trước khi dựng dài.

Trong thư mục sản xuất đã có dự án npm, nếu cần và được phép, cài cục bộ từ nguồn chính thức. Lưu khóa phiên bản bên dự án sản xuất. Không tự mở tài khoản, cài toàn hệ thống, tải mã lạ hoặc tắt bảo mật trình duyệt.

```text
node --version
ffmpeg -version
ffprobe -version
npm install --save-exact hyperframes@0.10.44 gsap@3.15.1
npx --no-install hyperframes --version
npx --no-install hyperframes render --help
```

Đối chiếu từng cờ với CLI đang chạy. Kiểm trình duyệt headless nhận được, phông có ký tự cần dùng, FFmpeg hỗ trợ H.264/AAC và ổ đĩa còn đủ cho dữ liệu trung gian. Dùng hồ sơ trình duyệt tạm riêng trong dự án; không mượn hoặc xóa khóa của hồ sơ cá nhân. Nếu công cụ không khởi động với sandbox bật, dừng bước đó và dùng môi trường tương thích có quyền.

## Bản thiết kế để agent tự triển khai

1. Ở dự án mới, tạo thư mục cảnh `stage/` có trang vào `index.html`. Trang không cuộn, không viền; kích thước hiển thị và bộ đệm hình thống nhất với đầu ra. Ví dụ vẽ ở tọa độ 1920×1080 nhưng quy đổi duy nhất một lần bằng 2/3 khi xuất 1280×720.
2. Phần tử gốc của composition khai báo `data-composition-id` duy nhất, `data-start`, `data-duration` tính bằng giây, `data-width`, `data-height`. Đồng nhất fps với lệnh render. Sau khi kiểm quyền dùng, chép bản GSAP trình duyệt từ `node_modules/gsap/dist/gsap.min.js` vào `stage/vendor/gsap.min.js` (giữ thông báo giấy phép), nạp bằng đường dẫn tương đối trước khi tạo timeline. Đặt hình, phông và âm thanh hợp lệ trong `stage/assets/`. Không trỏ ngược tới `../node_modules`, dùng liên kết tượng trưng ra ngoài hoặc dựa vào CDN khi render với `--refuse-outside-files`. Với nhạc, khai báo điểm vào, thời lượng và `data-track-index` riêng. Đừng vừa phát audio trong trình duyệt vừa trộn lại bài ở bước xuất.
3. **Chọn công cụ theo lớp.** HTML cho khối bố cục và chữ cần sửa. SVG cho đường cong, mặt nạ, biểu tượng hoặc chữ tự vẽ. Canvas 2D cho dải biến dạng, sóng và nhiều chi tiết cùng chuyển động. Không cần dùng cả ba. Với chữ Việt, tải phông cục bộ có quyền dùng và chờ phông sẵn sàng trước khi đo.
4. **Một đồng hồ.** Tạo timeline GSAP ở trạng thái dừng, đăng ký trong `window.__timelines` dưới đúng khóa composition. Cho một giá trị thời gian đi tuyến tính từ 0 đến cuối. Khi tài sản sẵn sàng, vẽ ngay khung 0, không đợi đồng hồ tiến. Mỗi lần nó đổi, vẽ lại trạng thái tuyệt đối tại giây đó. Thêm nhãn ở các mốc câu nhạc. Thay đổi tốc độ bằng easing của động tác, không làm cong đồng hồ âm thanh.
5. **Một khung tự đứng được.** Ở thời điểm t, lấy cảnh chứa t, tính thời gian cục bộ từ điểm vào, nội suy tư thế, lấy dữ liệu cường độ đã đo rồi vẽ nền → vật chính → lớp che → chữ → lớp hoàn thiện. Khôi phục transform, alpha, mặt nạ và chế độ hòa trộn trước cảnh sau. Dùng tham số hạt cố định theo mã vật thể. Không dựa vào đồng hồ hệ thống, số lần vẽ, bộ đếm tích lũy hay việc khung trước từng chạy.
6. Kiểm bằng cách tua thẳng đến một khung giữa, lùi về đầu rồi quay lại khung đó, cuối cùng đi tới nó từ một cảnh khác. Nếu kết quả khác, tìm trạng thái rò rỉ, phông tải chậm hoặc ngẫu nhiên không khóa. Phải sửa trước khi tăng số tiến trình.

## Thử ít nhưng đúng chỗ

Với phim toàn bài, chọn **ba phép thử** trước khi dựng hàng loạt. Giữ đúng nhạc, kích thước và fps đích. Có thể gộp phép thử nếu một đoạn chứng minh được hai việc.

| Đoạn | Điều phải thấy và nghe |
|---|---|
| Câu hát thưa | Chủ thể làm một việc rõ ràng; khi bass rút hoặc giọng lấy hơi, chuyển động cũng giảm. |
| Câu hát dày hoặc điệp khúc trở lại | Thấy vật chịu lực theo bass dù trống vẫn đều; mô-típ cũ đã đổi vai trò. |
| Điểm chuyển khó nhất | Lực từ cảnh trước đi qua điểm chạm và để lại hệ quả ở cảnh sau. |

Gói đoạn thử phải đại diện phần mở, phần giữa, cao trào và ít nhất một điểm nối khó; không dùng một clip bắt mắt để suy ra cả bài. Có thể dùng vài clip ngắn thay vì dựng nguyên phim. Chọn hai đoạn có lời đủ dài để nghe trọn câu và thấy chuyển động trước, sau điểm rơi. Nếu không đủ lời, chọn hai câu nhạc tương phản. Với đoạn ngắn, có thể thử ngay toàn đoạn. Phép thử kỹ thuật 3–5 giây quanh mối nối không thay cho nghe cả câu.

Từ thư mục chứa `stage/`, giả sử điểm biến đổi ở giây 12 và thư mục xuất đã có. Đổi các mốc theo bảng nhịp thật. Dùng các tên tệp mới sau mỗi vòng.

```text
npx --no-install hyperframes lint ./stage
npx --no-install hyperframes render ./stage -o pilot-v01.mp4 --start=10 --end=14 --fps=30 --quality=looks --crf=17 --workers=1 --no-browser-gpu --no-best-effort --refuse-outside-files
```

1. Kiểm tệp thử thực sự dài 4 giây, có 120 khung và đúng đoạn nhạc. Kiểm giây thứ hai của mẫu so với giây 12 bản gốc, không so với giây thứ hai bản gốc.
2. Xem ở tốc độ thường, tốc độ nửa, không tiếng, rồi soi từng khung quanh cú đổi. Tâm hình có nhảy? Có khung rỗng? Điểm chạm đến **đúng nốt** hay chỉ bắt đầu nhúc nhích khi nốt đã qua?
3. Theo [cách duyệt không tiết lộ kịch bản](04-delivery.md), đưa các mẫu có âm cho người duyệt trước khi nói mình muốn họ thấy gì. Ghi mốc vướng, không gợi sẵn đáp án. Kiểm thêm cảnh tối, cảnh đông, chữ dài nhất và credit.
4. Sửa lỗi gốc rồi thử lại đúng khoảng đó. Lưu đoạn đã duyệt cùng thời gian, phiên bản và tham số. Chỉ sau khi nghiệm thu phần hình + tiếng đồng thời ở 1× mới xuất dài. Nếu bản trước đã bị chê, phải có phản hồi rõ trên mẫu đại diện cho phép đi tiếp; không có phản hồi thì giữ trạng thái chờ, làm phần dễ sửa và chưa render cả bài.

## Đo tốc độ trên cùng một việc

So 1 và 3 worker nếu máy cho phép. Giữ nguyên máy, bản dựng, đoạn khung, tài sản, phông, cách khởi động, fps, độ phân giải và mã hóa. Ghi thời gian từ khi chạy đến khi có tệp, bộ nhớ và lỗi; thử lại nếu có tải nền hoặc lần đầu phải nạp tài sản. Số worker không nói lên số GPU.

Đếm khung, so mối nối và nội dung. Mã băm tệp giống nhau chỉ xác nhận cùng dữ liệu của **hai tệp đã so**. Khác mã có thể do metadata hoặc cách nén. Nếu so khung giải mã, dùng cùng định dạng điểm ảnh và ghi rõ so toàn bộ hay lấy mẫu; đừng suy rộng từ ảnh thu nhỏ. Chỉ tăng worker khi nhanh hơn và hình, âm vẫn đạt. Đo riêng một cảnh nặng trước khi ngoại suy cho cả bài.

## Xuất toàn bộ và khôi phục

Bỏ giới hạn thời gian của lệnh thử. Ví dụ dưới dùng ba worker và dựng hình bằng phần mềm; điều chỉnh theo phép đo của máy thật.

```text
npx --no-install hyperframes render ./stage -o master-v01.mp4 --fps=30 --quality=looks --crf=17 --workers=3 --no-browser-gpu --no-best-effort --refuse-outside-files
```

- Đo riêng thời gian chuẩn bị, chụp khung, mã hóa và tổng thời gian. Có công đoạn chạy chồng lên nhau, không cộng số liệu từng đoạn thành tổng. Khi báo tiến độ ghi rõ `khung đã chụp / tổng khung` và trạng thái ghép, không đổi tỷ lệ chụp thành tỷ lệ hoàn thành toàn việc.
- Trước lần chạy dài, lưu **gói phục hồi riêng tư được phép** ngoài ổ tạm: tài liệu sản xuất, mã của dự án mới, phiên bản, bảng nhịp, vị trí hợp pháp cùng mã kiểm của tài sản, lệnh kết xuất và các mốc kiểm. Không đóng gói token, cache, hồ sơ trình duyệt hay âm thanh không có quyền sao lưu. Xác minh có thể đọc lại. Kho hướng dẫn này không phải nơi lưu gói.
- Nếu chỉ còn MP4 và cần bản nhẹ, nén từ master đã kiểm. Không gọi bản tái dựng từ MP4 là mã nguồn gốc.
- Muốn biết renderer hay encoder, xem lệnh, log và metadata thật. `software gpu` hoặc `libx264` không phải bằng chứng có phần cứng GPU chuyên dụng.

### Dựng theo cuộn khi máy tạm có thể ngắt

1. Chia ở ranh câu nhạc, dùng khoảng khung nguyên không trùng. Ví dụ ở 30 fps, cuộn `[300, 480)` có 180 khung. Khung cục bộ 0 phải vẽ trạng thái F300 của phim ở 10 giây, không khởi động lại hạt, camera hoặc nhạc từ 0. Kiểm cách công cụ hiểu biên cuối bằng số khung giải mã.
2. Lưu một hàng cho mỗi cuộn: `ID · [vào, ra) · phiên bản cảnh và đầu vào · thông số xuất · số khung đọc được · SHA-256 tệp · nơi lưu đã mở lại · trạng thái`. Chỉ đánh dấu xong sau khi kiểm. Nếu được phép, lưu cuộn đã đạt cùng bảng này ngoài ổ tạm.
3. Khi kết nối lại, kiểm tiến trình còn chạy, đối chiếu phiên bản, mã băm và số khung. Dựng lại phần thiếu, lỗi hoặc phụ thuộc vào thay đổi. Nếu sửa tư thế ở biên, kiểm cả cuộn kề; nếu đổi đồng hồ, rà toàn bộ mốc bị ảnh hưởng. Không mặc định có thể tiếp tục một tệp đang ghi dở.
4. Rà `ra trước = vào sau`, tổng bằng N, cùng thông số và dấu thời gian liên tục. Ghép hình rồi trộn **một lần** từ bản âm đã khóa để tránh độ trễ AAC lặp. Xem qua từng mối nối trên tệp ghép và kiểm lại từ đầu đến cuối. Tổng thời gian các cuộn chạy song song không phải thời gian người nhận chờ.

**Nguồn kỹ thuật:** [Composition của HyperFrames](https://hyperframes.heygen.com/concepts/compositions), [CLI chính thức](https://github.com/heygen-com/hyperframes/blob/main/packages/cli/README.md), [hướng dẫn render](https://github.com/heygen-com/hyperframes/blob/main/docs/guides/rendering.mdx), [GSAP Timeline](https://gsap.com/docs/v3/GSAP/Timeline/). Tài liệu trực tuyến có thể khác phiên bản đang cài.

[Tiếp: kiểm định và nén](04-delivery.md) · [Về quy trình](../AGENTS.md)
