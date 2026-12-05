# NGHỆ THUẬT CHUYỂN CẢNH MƯỢT & ĐẠO DIỄN HÌNH ẢNH TRÊN GOOGLE FLOW (V3.0)
## Tài liệu Kỹ thuật Đạo diễn cho Seri 3D Voxel "LÀNG NGHỀ CODE TAY"

> **VẤN ĐỀ CỐT LÕI CẦN TRIỆT TIÊU:** Video hoạt hình tạo bằng AI thường bị cảm giác **"giật cục như ghép slide ảnh động"** vì: (1) Hết cảnh A cắt phụp sang cảnh B không có cầu nối thị giác/âm thanh; (2) Hai shot liên tiếp lệch ánh sáng, lệch tầm mắt hoặc vi phạm quy tắc góc máy 30°/180°; (3) Đầu mỗi clip AI nhân vật đều đứng khựng 0.5 giây rồi mới bắt đầu cử động.
> Tài liệu này quy định **7 Kỹ thuật Chuyển cảnh Điện ảnh** và **Quy trình Cắt Đầu–Đuôi trong Scenebuilder / NLE** bắt buộc áp dụng cho toàn bộ 10 tập phim.

---

## 1. QUY TẮC VÀNG TRONG SCENEBUILDER: "GỌT ĐẦU 8 FRAME — GỌT ĐUÔI 10 FRAME"

Khi Veo / Google Flow sinh một clip 6–8 giây từ ảnh tham chiếu:
- **0.3 giây đầu (`8 frames` ở 24fps):** Nhân vật thường đứng "tĩnh" ở tư thế thẻ tham chiếu trước khi bắt đầu diễn.
- **0.4 giây cuối (`10 frames`):** Chuyển động thường chậm lại hoặc biến dạng nhẹ ở rìa vật thể.
- **Kỷ luật bắt buộc khi dựng:**
  1. Không bao giờ ghép nguyên xi clip thô 8.0s từ đầu đến cuối! Luôn kéo thanh cắt (Trim Handles) trong **Scenebuilder** (hoặc Premiere / DaVinci) bỏ đi `6–10 frames` đầu ("dead start") để vào cảnh là **nhân vật ĐÃ ĐANG TRONG ĐÀ CHUYỂN ĐỘNG (Cut into Motion)**.
  2. Nếu cần nối dài cùng một góc máy (Shot A → Shot B nối liền), tua đến giây thứ `5.5–6.5` lúc hình ảnh sắc nét nhất (TRƯỚC KHI cuối clip bị trôi), bấm **Save Frame** rồi nạp làm **First Frame** cho Shot B, sau đó cắt bỏ phần đuôi thừa của Shot A ngay tại đúng frame vừa trích xuất! Cú nối sẽ liền mạch không nhìn thấy vết cắt.

---

## 2. BẢY KỸ THUẬT CHUYỂN CẢNH MƯỢT MÀ (BẮT BUỘC GHI RÕ Ở MỌI CUỐI CẢNH)

Trong kịch bản V3, **không một cảnh nào được phép kết thúc trống không**. Giữa Cảnh `N` và Cảnh `N+1` bắt buộc sử dụng một trong 7 cầu nối sau:

### Kỹ thuật 1: `VISUAL MATCH-CUT` (Cắt đồng dạng hình khối / chuyển động)
Đặt vật thể cuối Cảnh A có cùng **hình dáng, màu sắc và vị trí trên khung hình** với vật thể đầu Cảnh B:
- *Ví dụ thực chiến trong Tập 01:*
  - Cuối Cảnh 1: Vòng tròn cam báo "Đang dò sóng" quay tròn chính giữa màn hình tablet của Tí → **Match-Cut** sang đầu Cảnh 2: Bánh xe đạp nan hoa tròn của bác thợ làng quay đúng tốc độ đó ở cùng tâm khung hình rồi máy quay mở rộng ra đường gạch đỏ!
  - Cuối Cảnh 4: Đốm lửa đỏ tròn trên đầu nén hương trước Cụ Tổ Server → **Match-Cut** sang đầu Cảnh 5: Đầu mũi mỏ hàn đồng đỏ rực của Bà Hai vừa nhấc khỏi giá đỡ trong làn khói nhựa thông mỏng!
  - Cuối Cảnh 6: Vành tròn bằng đồng của chiếc kính lúp trên bàn Chị Tư QA → **Match-Cut** sang đầu Cảnh 7: Vành chuông đồng tròn báo động trên đỉnh cột cáp ven đê dưới nắng hoàng hôn!

### Kỹ thuật 2: `CUT-ON-ACTION` (Cắt ngay giữa đỉnh chuyển động vật lý)
Thay vì đợi nhân vật đặt xong vật xuống bàn rồi mới cắt máy, hãy cắt **ngay giữa lúc cánh tay đang hạ xuống**:
- Shot A (Trung cảnh): Ông Cả Bàn giơ tay cầm cuốn Sổ Dòng hạ xuống mặt bàn (cắt ở lưng chừng khi sổ cách mặt bàn 10cm).
- Shot B (Cận cảnh mặt bàn): Cuốn Sổ Dòng chạm xuống mặt gỗ cái *cộp* dứt khoát!
- *Tác dụng:* Mắt khán giả bị hút theo quán tính vật lý nên hoàn toàn không nhận ra sự chuyển đổi góc máy.

### Kỹ thuật 3: `FOREGROUND WIPE` (Cắt quét qua vật cản tiền cảnh)
Để một vật thể tối màu đi ngang che kín ống kính ở giây cuối Cảnh A (thân cột gỗ đình làng, bóng lưng áo khoác nâu của Anh Sáu đi ngang ống kính, cánh cửa gỗ khép lại) → nối thẳng vào giây đầu Cảnh B khi ống kính lướt ra khỏi thân cây nhãn hoặc cột hiên nhà tiếp theo!
- **Cụm prompt cuối Cảnh A:** `camera pans right until a dark wooden temple pillar fills the entire foreground frame in dark silhouette.`
- **Cụm prompt đầu Cảnh B:** `camera reveals from behind a dark wooden porch pillar into a sunlit courtyard...`

### Kỹ thuật 4: `SOUND BRIDGE: J-CUT & L-CUT` (Bắc cầu âm thanh ElevenLabs + SFX)
Đây là vũ khí số 1 để liên kết tâm lý khán giả:
- **J-Cut (Tiếng đi trước hình `1.2 – 2.0 giây`):** Khi hình ảnh Cảnh 4 (Tí ôm hộp gỗ bước ra khỏi cổng đình) còn chưa kết thúc, tiếng *khò khè... lạch cạch* của ổ cứng bệnh nhân và câu *"Suỵt! Đứng im ngoài bậc cửa..."* của Bà Hai (Cảnh 5) đã vang lên trước! Khán giả tò mò trước 1.5 giây rồi mới thấy hình Bà Hai áp ống nghe đồng vào máy.
- **L-Cut (Hình sang cảnh mới, tiếng cảnh cũ ngân lại `1.5 giây`):** Câu nói đanh thép của Ông Cả Bàn ở sân đình (Cảnh 13) vẫn vang vọng nốt chữ cuối trong khi hình ảnh đã chuyển sang bóng chiếc xe bạc của Giám Đốc lăn bánh rời khỏi cổng làng trong nắng gắt.

### Kỹ thuật 5: `OBJECT / PROP RELAY` (Chuyển cảnh theo hành trình đạo cụ)
Dùng một đạo cụ di chuyển làm "sợi chỉ đỏ" xuyên qua nhiều bối cảnh:
- Hộp gỗ thông đựng **Bo Mạch Nhịp** được Ông Cả trao ở Đình (Cảnh 4) → đặt xuống bàn Bà Hai hàn tụ (Cảnh 5) → gài vào Hộp Thử Tải đóng dấu đỏ của Chị Tư (Cảnh 6) → trao tận tay Anh Sáu dưới chân cột cáp đê (Cảnh 7). Khán giả luôn biết nhân vật đang ở chặng mấy của nhiệm vụ!

### Kỹ thuật 6: `LIGHT & TEMPERATURE PROGRESSION` (Chuyển màu ánh sáng theo giờ trong ngày)
 Khoá cứng bảng nhiệt độ màu (Color Temperature) tăng giảm mượt mà từ sáng đến đêm để các cảnh trong cùng một buổi không bị "nhảy nắng" (cảnh trong râm cảnh nắng chói bất thường):
- **Sáng sớm (06:00–08:00):** `Soft golden-pink morning mist, 4800K warm slant sunlight, long soft shadows`.
- **Trưa – Đầu chiều (09:30–14:30):** `Clear crisp overhead daylight, 5600K clean bounce light under warm wooden eaves`.
- **Hoàng hôn ven đê (16:30–17:45):** `Rich amber-orange golden hour sunset, 3500K rim light, warm purple-brown shadows`.
- **Tối quây quần trong nhà (19:00–21:30):** `Cozy warm tungsten/oil-lamp interior glow, 2700K amber pools of light against soft cool indigo window shadows`.
- **Đêm khuya Đình Làng (23:30–00:30):** `Deep midnight slate-blue moonlight shafts, 6500K cool silver rim contrasted with pinpoint warm 2200K amber server LEDs`.

### Kỹ thuật 7: `REACTION ANCHOR CUT` (Neo cảm xúc người nghe trước khi chuyển ý)
Trước khi kết thúc một cảnh đối thoại căng thẳng, **luôn giữ 1.5–2.0 giây cận cảnh gương mặt không lời (`MODE C — MOUTH CLOSED`)** của người chịu tác động mạnh nhất (ví dụ: bàn tay Ông Cả khựng lại trên trang giấy trắng, hoặc ánh mắt Tí nhìn theo chiếc cầu chì cháy) rồi mới chuyển cảnh. Tuyệt đối không cắt phụp ngay sau âm tiết cuối cùng của câu thoại!

---

## 3. QUY TẮC GÓC MÁY CHỐNG GIẬT HÌNH (30-DEGREE & EYELINE RULES)

1. **Quy tắc 30 Độ (30-Degree Rule):** Không bao giờ cắt nối trực tiếp hai shot của cùng một nhân vật có kích thước khung hình và góc máy gần giống nhau (sẽ tạo cảm giác giật *Jump-Cut* lỗi AI). Nếu Shot 1 là Trung cảnh góc thẳng (`Medium Shot`), Shot 2 bắt buộc phải nhảy hẳn vào Cận cảnh góc chéo 35 độ (`Close-Up 3/4`) hoặc cắt sang Cận tay (`Insert Hands`)!
2. **Quy tắc Chênh Lệch Tầm Mắt Trẻ Em – Người Lớn (Child vs Adult Eyeline):**
   - Tí cao `142cm`, Ông Cả Bàn cao `168cm`, Anh Sáu cao `175cm`.
   - Khi cắt sang cận mặt Ông Cả nói với Tí: thêm cụm `looking slightly downward toward right foreground`.
   - Khi cắt sang cận mặt Tí nói với Ông Cả / Anh Sáu: thêm cụm `tilting head slightly upward toward left foreground`.
   - Chi tiết nhỏ này làm hai shot rời ghép lại trông như hai nhân vật đang đứng đối diện thật sự 100%!
3. **Quy tắc Góc Qua Vai (Over-The-Shoulder — OTS):**
   - Khi quay từ sau vai Nhân vật A nhìn sang mặt Nhân vật B, **BẮT BUỘC nạp Thẻ Lưng (`_BACK_REF`) của Nhân vật A vào Ô Ingredient 2** (hoặc mô tả chính xác gáy/búi tóc/cổ áo sau lưng theo Bible V3) để AI không vẽ nhầm mặt trước ra sau gáy!
