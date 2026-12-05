# QUY TRÌNH SẢN XUẤT CHUẨN (MASTER SOP V3.0): GOOGLE FLOW + ELEVENLABS
## Dành cho Seri Hoạt Hình 3D Voxel "LÀNG NGHỀ CODE TAY" (10 Tập × Mùa 1)

Quy trình 6 cổng khoá cứng dưới đây là kim chỉ nam vận hành cho mọi tập phim từ Tập 01 đến Tập 10, kết hợp chặt chẽ giữa **Bible Khoá Nhân Vật 360°**, **Thu âm Audio-First trên ElevenLabs** và **Kỹ thuật Dựng Chuyển Cảnh Mượt trên Google Flow Scenebuilder**.

---

## CỔNG 1: ĐỐI CHIẾU SỔ CÁI LIÊN TỤC & HỢP ĐỒNG ĐẦU VÀO
Trước khi sản xuất Tập `N`, bắt buộc mở Sổ Cái cuối Tập `N-1` kiểm tra 5 thông số bất biến:
1. Số ngày còn lại trên bảng phấn sân đình trước hạn chót Rằm Tháng Tám (`100 → 0`).
2. Trạng thái vật lý của các đạo cụ định danh (`Tablet Tí` đã sập nguồn nằm đáy ba lô từ cuối Tập 1 cho tới đêm tháo pin Tập 9; `Bút chì gỗ vàng` của mẹ luôn cài túi áo Tí từ Tập 2; `Sổ Dòng` và các mảnh `Dòng Đầu Tiên` đã thu thập).
3. Tần suất buột miệng gọi *"Tổng Đài ơi"* của Tí giảm dần đúng lộ trình trưởng thành.
4. Mùa màng và ánh sáng khớp lịch thực tế Bắc Bộ (Tháng 6 nắng đầu hạ → Tháng 7 nắng gắt hạn hán → Tháng 8 mưa ngâu/thu sớm → Giữa tháng 9 bão lớn & trăng Rằm Trung Thu sau bão).

---

## CỔNG 2: SẢN XUẤT ÂM THANH TRƯỚC — NGUYÊN TẮC AUDIO-FIRST TRÊN ELEVENLABS
1. **Không bấm sinh video trước khi có file thoại!** Toàn bộ lời thoại và lời `DẪN` của tập phim phải được sinh trên ElevenLabs theo đúng thông số `casting_locked_v3.json` trước tiên.
2. **Dựng Trục Âm Thanh Nháp (Radio-Play Timeline):**
   - Đặt toàn bộ file thoại lên timeline phần mềm dựng (Premiere / DaVinci Resolve), chèn khoảng nghỉ tự nhiên (`0.3s–0.8s`), tiếng động chính (tiếng gõ phím cơ, tiếng kẻng Bác Mão, tiếng ổ cứng rít) và thiết lập gối âm **J-Cut / L-Cut (`1.5 giây`)** ở các điểm chuyển cảnh.
   - Ghi lại độ dài chính xác bằng giây của từng nhịp thoại (ví dụ `4.8s`, `6.2s`) để quyết định độ dài clip và điểm cắt hành động trên Google Flow.
3. **Chuẩn hoá phát âm tiếng Việt:**
   - Nhân vật miền Bắc đọc `hai nghìn`, `vào`, `bảo`; Tí (Nam Sài Gòn) đọc `hai ngàn`, `vô`, `biểu`, `nghen`, `trỏng`.
   - Mọi con số viết thành chữ 100%; các từ `oai-phai`, `sơ-vơ`, `vi-rút`, `am-pe` phiên âm rõ trong văn bản nạp TTS nhưng giữ nguyên chuẩn chính tả trong file phụ đề `.srt` rời.

---

## CỔNG 3: KỶ LUẬT NẠP 3 Ô INGREDIENTS TRÊN GOOGLE FLOW
1. Sinh đủ **32 Thẻ Tài Sản Gốc 16:9 nền `#E5DDD3`** từ file `bo-prompt-32-ingredients-goc-360-flow.md` và lưu cố định trong Asset Folder của dự án trên Flow.
2. Quy tắc chọn thẻ đúng góc quay:
   - **Góc chính diện / chếch 3/4 mặt trước:** Nạp thẻ `_FRONT.png`.
   - **Góc quay qua vai từ phía sau (Over-The-Shoulder):** Nạp thẻ `_BACK_OTS.png` của người đứng tiền cảnh + thẻ `_FRONT.png` của người đối diện + thẻ `SET_*` bối cảnh!
   - **Cảnh đại cảnh có từ 3 nhân vật trở lên (Họp đình, Bữa cơm, Hội thi):** Sinh 1 ảnh tĩnh Keyframe 16:9 bằng **Imagen trong Flow** trước, duyệt đúng trang phục và chiều cao từng người theo bảng cm trong Bible V3, sau đó đưa sang **Frames to Video** làm **First Frame**.

---

## CỔNG 4: CÔNG THỨC PROMPT 6 TẦNG & 3 CHẾ ĐỘ KHẨU HÌNH
Mọi prompt tiếng Anh đưa vào Google Flow tuân thủ cấu trúc 6 tầng:
1. **Global Voxel Style Lock:** Khối phong cách Micro-Beveled Voxel nguyên văn.
2. **Camera, Lens & Transition Cue:** Cỡ cảnh, hướng máy, chuyển động dolly/pan và điểm nối đầu/cuối cảnh (Match-Cut / Foreground Wipe).
3. **Verbatim Character Anchor + Eyeline:** Dán nguyên văn khối mô tả nhân vật kèm hướng tầm mắt chênh lệch chiều cao (`looking slightly downward` cho người lớn / `tilting head upward` cho Tí `142cm`).
4. **Physical Action + Mouth Sync Mode:**
   - `MODE A (On-Screen Speaking — 35%)`: Cận/trung cảnh người đang nói, miệng cử động rõ nhịp câu.
   - `MODE B (Cutaway / OTS / Hands-in-Action — 45%)`: Cận tay thao tác nghề, góc qua vai hoặc phản ứng người nghe ngậm miệng.
   - `MODE C (Narrator / Silent Beat — 20%)`: Khoá cứng `mouth completely closed, no speaking` khi phát giọng `DẪN` hoặc khoảng lặng cảm xúc.
5. **Master Set & Time-of-Day Color Temperature:** Khoá nhiệt độ màu theo đúng buổi (`4800K` sáng sớm → `5600K` trưa → `3500K` hoàng hôn → `2700K` đèn dầu tối → `6500K + 2200K LED` đêm đình làng).
6. **Hard Negative Constraints:** `No readable text, no letters, no numbers, no watermarks, no blurry sidebars, no realistic pores, no glossy spherical Pixar eyes, no morphing clothes.`

---

## CỔNG 5: GỌT KHUNG HÌNH SCENEBUILDER & HẬU KỲ KHÔNG GIAN ÂM THANH
1. **Gọt đầu 8 frames — Gọt đuôi 10 frames:** Cắt bỏ phần khựng đầu/cuối của mọi clip AI để nối vào giữa đà chuyển động (`Cut-on-Action`).
2. **Nối chuỗi `Save Frame → Starting Frame`:** Áp dụng bắt buộc cho các chuỗi hành động liên tục tại một vị trí (Cụ Tổ chớp đèn, Chị Tư gạt công tắc thử tải, Tí gõ phím).
3. **Đồng bộ không gian âm thanh (Acoustic Glue):** Tắt hoàn toàn tiếng nói tự sinh của Veo; trải lớp **Room Tone** riêng cho từng bối cảnh ở mức `-30 dBFS`; áp chung Reverb gỗ mộc nhẹ cho các nhân vật đứng cùng phòng; chuẩn hoá đầu ra **`-14 LUFS` / `-1.0 dBTP`**, xuất phụ đề `.srt` riêng biệt.

---

## CỔNG 6: DANH SÁCH KIỂM ĐỊNH 18 ĐIỂM TRƯỚC KHI XUẤT BẢN
1. [ ] Không còn bất kỳ ảnh tham chiếu nào dính viền mờ hai bên.
2. [ ] Kiểu mắt voxel bo góc nâu ấm đồng nhất giữa Tí và toàn bộ người lớn.
3. [ ] Đúng chênh lệch chiều cao (`Tí 142cm` đứng ngang ngực `Ông Cả 167cm` và `Anh Sáu 175cm`).
4. [ ] Đúng mã màu trang phục đầu–chân và râu bạc của Ông Cả ở mọi góc máy.
5. [ ] Góc quay qua vai (OTS) giữ đúng búi tóc/đuôi tóc và lưng áo trơn không mọc hoạ tiết lạ.
6. [ ] Không tự mọc tablet sáng xanh, ba lô hay kính lúp ở các cảnh tay không.
7. [ ] Màn hình tablet của Tí tắt đen 100% từ cuối Cảnh 7 Tập 01 đến hết Tập 08.
8. [ ] Nhân vật phụ (Mẹ Tí, Anh Nam, Bác Mão, Khoa) giữ đúng mặt và trang phục xuyên suốt các tập.
9. [ ] 0 chữ cái hoặc con số đọc được lọt vào biển hiệu, màn hình, giấy tờ, lá bùa.
10. [ ] 0 nhân vật mấp máy miệng khi đang phát giọng `DẪN` hoặc khi đang lắng nghe.
11. [ ] Mọi điểm chuyển cảnh đều có cầu nối mượt (`Match-Cut / Wipe / Cut-on-Action / J-L Cut`).
12. [ ] Giữ đúng trục 180 độ và quy tắc lệch góc tối thiểu 30 độ giữa hai shot nối tiếp.
13. [ ] Không có xe tự hành hoặc sóng đám mây hoạt động bên trong Vòm Lưới Đồng Cổng Làng.
14. [ ] Mọi chi tiết kỹ thuật phần cứng/phần mềm đều hợp lý, không ma thuật hoá Cụ Tổ.
15. [ ] Tí giữ đúng xưng hô và từ vựng miền Nam (`con — ông ngoại`), dân làng giữ chuẩn phương ngữ Bắc Bộ.
16. [ ] Các mảng miếng hài diễn ra tự nhiên qua tình huống, không có đoạn độc thoại rao giảng đạo lý.
17. [ ] Sổ Cái Liên Tục cuối tập khớp 100% với đầu tập kế tiếp.
18. [ ] Master âm thanh chuẩn `-14 LUFS` có Room Tone liền mạch, file `.srt` sạch lỗi chính tả.
