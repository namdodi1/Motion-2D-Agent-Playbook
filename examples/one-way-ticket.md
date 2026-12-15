# Ví dụ điền mẫu · Vé một chiều

Đây là bài tập thiết kế mới, chưa render. Mục đích là học cách ra quyết định. Không có bài nhạc hay tệp phim đi kèm.

**Đề bài:** 24 giây, ngang 1280×720, 30 fps, xem trên điện thoại. Một chiếc vé xe cũ muốn rời khỏi quyển sổ. Nó chạy qua cả thành phố rồi ta nhận ra thành phố chính là những dòng chữ trên vé. Cuối cùng lỗ bấm của vé trở thành một ô cửa còn sáng. Cảm xúc cần giữ: nhỏ bé nhưng tự do.

**Âm giả định cho bài tập:** bản gõ và bass nguyên tác, 120 BPM, 4/4, phách 0 ở 0 giây; 1.152.000 mẫu mỗi kênh tại 48 kHz. Khi làm thật phải có quyền và đo lại bản thu. Mỗi phách 15 khung, mỗi ô nhịp 60 khung. 12 ô nhịp bằng 720 khung.

## Bảng nhịp đã điền

| Cảnh / hồi | Giây [vào, ra) | Khung [vào, ra) | Dài | Sự kiện âm → điểm hình | Cầu nối |
|---|---|---|---:|---|---|
| A · Gieo | [0, 2) | [0, 60) | 60 | Tiếng bấm khô ở 0,5 s → thủng lỗ tròn tại F15 | Lỗ tròn giữ tâm x=0,32; y=0,50 |
| B · Đáp | [2, 6) | [60, 180) | 120 | Tiếng gõ kép 3 và 3,5 s → hai chân vé bật ở F90, F105 | Mép giấy chéo vút sang phải |
| C · Mở | [6, 12) | [180, 360) | 180 | Trầm vào ở 6 s → F180 đường xé thành đường ray; mỗi nhịp sau thêm một lớp phố | Cửa toa tàu che phố, giữ một ô đèn |
| D · Nén | [12, 14) | [360, 420) | 60 | Tắt bass ở F360 → phố đứng; tiếng lấy hơi ở F405 → cửa co lại | Cửa co đúng hình lỗ bấm |
| E · Phá | [14, 20) | [420, 600) | 180 | Cú trầm F420 → thả rộng khung; tới F450 thấy toàn bộ phố là chữ trên vé | Một ký tự tách ra làm cửa sổ |
| F · Trả | [20, 24) | [600, 720) | 120 | Nốt cuối F675 → cửa ở đúng vị trí lỗ bấm đầu tiên bật sáng | Giữ đến F719, bóng đèn hạ dần |

Rà soát: 60 + 120 + 180 + 60 + 180 + 120 = **720**. Không có F720 trong tệp. Đoạn nghỉ 12–14 giây chỉ là âm trầm ngừng, không phải tắt hết tiếng.

## Khóa hình

- Nền giấy xám ấm `#F4EADB`, khối mực tím đen `#231C39`, đối trọng xanh `#227C83`. Chỉ dùng vàng `#FFBA41` cho phần ánh sáng đi qua lỗ. Vàng trên giấy nhạt cần một viền mực hoặc đặt trước khối tối.
- Dấu hiệu giữ lại: một góc khuyết của vé và hạt sáng luôn nằm ở cạnh trái của lỗ. Đoạn tàu chạy, cửa sổ vẫn có góc khuyết ấy. Không cần viết chữ giải thích cú lộ.
- Bốn khung: F22 nhìn rõ lỗ bấm; F252 có tàu và phố ở ba lớp; F450 nhận ra chữ in; F696 chỉ một đèn sáng. Ở cỡ 320×180, nếu F450 vẫn chỉ giống một sơ đồ đường tàu, tách khoảng âm và lộ góc khuyết sớm hơn.

## Thử hai cách đặt lực

Giả sử ở cuối C, kick rơi vào phách 1 và 3 của mỗi ô nhịp, còn nốt bass cuối vào giữa hai kick và ngân tới lúc phố dừng. Dựng hai bản **[10, 14) giây**, cùng bản âm và góc máy. Các mốc sau thuộc bảng trên, không tăng thời lượng. Bản A cố ý vi phạm mốc dừng để nghe và nhìn rõ lỗi.

| Giây phim · khung | Âm giả định | Bản A: chỉ bám kick | Bản B: tách hai lực |
|---|---|---|---|
| 10 · F300 | Kick | Cả phố nảy | Bánh tàu chạm khe ray |
| 10,5 · F315 | Bass vào giữa hai kick | Phố đã hạ, không còn lực | Đường ray võng xuống kéo theo hàng nhà |
| 11 · F330 | Kick, bass còn ngân | Cả phố nảy lại | Bánh tàu gõ khe tiếp theo, đường ray vẫn cong |
| 12 · F360 | Bass dứt, trống còn | Phố nảy thêm lần nữa, lấn vào khoảng nghỉ | Ray nhả lực, phố dừng; ánh sáng tiếp tục đi theo tiếng gõ |

Cho người chưa biết cách chia lớp xem cả hai ở 1×, không nói trước bản nào được kỳ vọng tốt hơn. Hỏi lúc nào thấy phố mất sức kéo và vì sao. Nếu không phân biệt được, thử cho đường ray cong rõ hơn hoặc bớt lớp nhà chuyển động. Đây là giả thuyết để thử, chưa phải kết quả duyệt.

## Đoạn thử để bác hoặc duyệt

Tiếp theo, thử điểm đổi thang nhìn ở **[12, 16) giây**: F360–479, 120 khung. Mốc cục bộ 0 ứng với F360 của phim. Cú nhấn F420 phải nằm ở khung **60** của đoạn thử.

| Khung phim | Tư thế và quyết định |
|---:|---|
| 360 | Dừng dòng nhà, còn ánh sáng qua cửa. Tâm cửa (0,32; 0,50), bán kính 84 px. |
| 405 | Cửa bắt đầu co. Chỉ khối xung quanh chuyển động để giữ mắt người xem. |
| 419 | Bán kính còn 42 px. Cạnh tối chiếm gần hết khung. |
| 420 | Giữ cùng tâm và đường viền 42 px, đổi phần trong mặt nạ. Nốt trầm đánh dấu khoảnh khắc đảo hướng. |
| 426 | Đường in lộ dần. Lớp tiền cảnh ra khỏi khung nhanh hơn lớp giữa. |
| 450 | Bề ngang vé vừa lọt khung, hé số ghế và mép xé. Người xem phải nhận ra thang nhìn mới. |
| 479 | Ổn định, chỉ còn ánh sáng di chuyển. Không kết phim ở đây; đoạn thử chỉ kiểm một bản lề. |

**Nếu chưa đạt:** tắt âm, cho người khác xem một lần. Nếu họ bảo “đổi từ phố sang vé” thay vì “phố nằm trên vé”, giữ một đoạn ray chạy xuyên phép đổi và cho nó nối thành nét chữ. Nếu vị trí cửa nhảy ở F420, so tọa độ sau khi đã áp dụng camera, không chỉ so tọa độ vật thể.

[Quy trình](../AGENTS.md) · [Bảng nhịp trống](../templates/cue-sheet.md) · [Hướng dẫn dựng](../guides/03-production.md)
