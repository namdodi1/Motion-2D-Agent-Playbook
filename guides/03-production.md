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

Từ thư mục chứa `stage/`, giả sử điểm biến đổi ở giây 12 và thư mục xuất đã có. Đổi các mốc theo bảng nhịp thật. Dùng các tên tệp mới sau mỗi vòng.

```text
npx --no-install hyperframes lint ./stage
npx --no-install hyperframes render ./stage -o pilot-v01.mp4 --start=10 --end=14 --fps=30 --quality=looks --crf=17 --workers=1 --no-browser-gpu --no-best-effort --refuse-outside-files
```

1. Kiểm tệp thử thực sự dài 4 giây, có 120 khung và đúng đoạn nhạc. Kiểm giây thứ hai của mẫu so với giây 12 bản gốc, không so với giây thứ hai bản gốc.
2. Xem ở tốc độ thường, tốc độ nửa, không tiếng, rồi soi từng khung quanh cú đổi. Tâm hình có nhảy? Có khung rỗng? Điểm chạm đến **đúng nốt** hay chỉ bắt đầu nhúc nhích khi nốt đã qua?
3. Lấy thêm khung tại cảnh tối, cảnh đông, chữ dài nhất và đoạn credit. Thử cùng một đoạn với 1 và 3 worker nếu máy cho phép; đo thời gian thực, bộ nhớ và lỗi. Chỉ tăng nếu đầu ra ổn định và tổng thời gian giảm. Số worker không nói lên số GPU.
4. Sửa lỗi gốc rồi thử lại đúng khoảng đó. Lưu đoạn đã duyệt cùng thời gian, phiên bản và tham số. Chỉ sau khi đạt mới xuất dài.

## Xuất toàn bộ và khôi phục

Bỏ giới hạn thời gian của lệnh thử. Ví dụ dưới dùng ba worker và dựng hình bằng phần mềm; điều chỉnh theo phép đo của máy thật.

```text
npx --no-install hyperframes render ./stage -o master-v01.mp4 --fps=30 --quality=looks --crf=17 --workers=3 --no-browser-gpu --no-best-effort --refuse-outside-files
```

- Đo riêng thời gian chuẩn bị, chụp khung, mã hóa và tổng thời gian. Có công đoạn chạy chồng lên nhau, không cộng số liệu từng đoạn thành tổng. Khi báo tiến độ ghi rõ `khung đã chụp / tổng khung` và trạng thái ghép, không đổi tỷ lệ chụp thành tỷ lệ hoàn thành toàn việc.
- Trước lần chạy dài, lưu **gói phục hồi riêng tư được phép** ngoài ổ tạm: tài liệu sản xuất, mã của dự án mới, phiên bản, bảng nhịp, vị trí hợp pháp cùng mã kiểm của tài sản, lệnh kết xuất và các mốc kiểm. Không đóng gói token, cache, hồ sơ trình duyệt hay âm thanh không có quyền sao lưu. Xác minh có thể đọc lại. Kho hướng dẫn này không phải nơi lưu gói.
- Nếu máy hay ngắt, chọn các đoạn độc lập theo câu nhạc, dùng biên khung nguyên và cùng đồng hồ tổng. So khung đầu/cuối từng đoạn, tổng số khung và dấu thời gian trước khi ghép. Nên ghép hình liên tục rồi trộn **một** bản âm từ gốc để tránh chèn độ trễ mỗi lần mã hóa AAC. Không mặc định CLI có thể nối tiếp một lần render dở.
- Khi mất kết nối, xác minh tiến trình thật và tệp đã chốt trước khi chạy lại; đừng chạy hai lô trùng. Nếu chỉ còn MP4 và cần bản nhẹ, nén từ master đã kiểm, không cần dựng lại cảnh. Không gọi bản tái dựng từ MP4 là mã nguồn gốc.
- Muốn biết renderer hay encoder, xem lệnh, log và metadata thật. `software gpu` hoặc `libx264` không phải bằng chứng có phần cứng GPU chuyên dụng.

**Nguồn kỹ thuật:** [Composition của HyperFrames](https://hyperframes.heygen.com/concepts/compositions), [CLI chính thức](https://github.com/heygen-com/hyperframes/blob/main/packages/cli/README.md), [hướng dẫn render](https://github.com/heygen-com/hyperframes/blob/main/docs/guides/rendering.mdx), [GSAP Timeline](https://gsap.com/docs/v3/GSAP/Timeline/). Tài liệu trực tuyến có thể khác phiên bản đang cài.

[Tiếp: kiểm định và nén](04-delivery.md) · [Về quy trình](../AGENTS.md)
