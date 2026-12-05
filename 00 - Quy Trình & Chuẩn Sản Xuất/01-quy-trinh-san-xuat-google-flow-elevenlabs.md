# QUY TRÌNH SẢN XUẤT CHUẨN (MASTER SOP): GOOGLE FLOW + ELEVENLABS
## Dự án: Seri Hoạt Hình 3D Voxel "LÀNG NGHỀ CODE TAY" (16:9 Master & 9:16 Cutdown)

Quy trình này được thiết kế chuyên biệt cho tổ hợp công cụ **Google Flow (Imagen + Veo + Scenebuilder)** và **ElevenLabs**, đặt **sự đồng nhất tuyệt đối của nhân vật, bối cảnh, khẩu hình và logic kịch bản** làm kỷ luật tối cao. Không sinh clip tự do khi chưa qua đủ các cổng khoá dưới đây.

---

## SƠ ĐỒ PIPELINE TỔNG THỂ (6 CỔNG KHOÁ CỨNG)

```
[Cổng 1: Bible & Sổ Cái] ──► Khoá logic truyện, trạng thái đạo cụ, không lỗ hổng timeline
        │
        ▼
[Cổng 2: Thu Âm ElevenLabs TRƯỚC] ──► Sinh toàn bộ thoại + DẪN chuẩn hoá, đo chính xác giây từng câu (Audio-First!)
        │
        ▼
[Cổng 3: Khoá Ingredients Sạch] ──► Ảnh chuẩn 16:9 nền phẳng #E5DDD3 (Nhân vật tay không / Đạo cụ rời / Bối cảnh trống)
        │
        ▼
[Cổng 4: Sinh Shot Google Flow] ──► Chia shot 5–8s khớp độ dài file thoại + Khoá 3 chế độ Khẩu hình + Nối First/Last Frame
        │
        ▼
[Cổng 5: Scenebuilder & NLE] ──► Dựng hình theo nhịp thoại, lọc âm rác Veo, lồng Room-Tone + SFX + BGM (-14 LUFS)
        │
        ▼
[Cổng 6: Kiểm Định QA 15 Điểm] ──► Duyệt sai lệch trang phục/mắt/ánh sáng/trục 180 độ trước khi xuất Master
```

> **NGUYÊN TẮC SỐ 1 (AUDIO-FIRST ANIMATION):** Trong hoạt hình chuyên nghiệp, **LUÔN LUÔN sinh file giọng đọc ElevenLabs và dựng nháp trục âm thanh (Radio Play / Animatic Audio) TRƯỚC KHI bấm sinh video trên Google Flow**. Khi biết chính xác câu thoại của Ông Cả Bàn dài `4.2 giây` hay `7.5 giây`, bạn mới chia đúng số lượng clip trên Google Flow và chọn đúng chế độ đóng/mở miệng, chấm dứt hoàn toàn cảnh nhân vật đứng đơ chờ hết câu hoặc nói chưa xong đã hết clip!

---

## GIAI ĐOẠN 1. KỶ LUẬT CHUẨN BỊ TÀI SẢN GỐC (ASSET HYGIENE CHO GOOGLE FLOW)

Google Flow cho phép nạp tối đa **3 Ingredients (nguyên liệu tham chiếu)** cho mỗi lần sinh video ở chế độ **Ingredients to Video**. Để nhân vật không bao giờ biến dạng qua hàng trăm cảnh, bộ ảnh gốc phải tuân thủ 5 luật thép:

### 1.1. Luật nền sạch & khung hình (Cấm tuyệt đối Blurred Pillarbox)
- Tất cả thẻ nhân vật (`CHAR_*`) và đạo cụ (`PROP_*`) phải xuất ở tỷ lệ **16:9 gốc (1920×1080)** trên **nền studio phẳng đơn sắc `#E5DDD3` (xám kem ấm trung tính)**, ánh sáng đều (soft studio key + fill), bóng đổ chân cực nhẹ.
- **TUYỆT ĐỐI CẤM** lấy ảnh dọc 9:16 ghép hai dải mờ hai bên (như bộ ảnh cũ trong `ban-ngang-landscape/`).
- **TUYỆT ĐỐI CẤM** để chữ có nghĩa, logo, watermark trong bất kỳ ảnh tham chiếu nào.

### 1.2. Luật tách rời Nhân vật và Đạo cụ cầm tay (Zero Baked-in Handheld Props)
- Ảnh tham chiếu gốc của nhân vật (`CHAR_01` đến `CHAR_06`) bắt buộc ở tư thế **đứng thẳng góc 3/4 nhẹ (15 độ), hai tay buông tự nhiên bên hông, bàn tay mở nhẹ KHÔNG cầm bất kỳ vật gì**.
  - `CHAR_03_TI_BASE`: Tí mặc hoodie cam, quần xám đá, giày sneaker đen — **KHÔNG đeo ba lô, KHÔNG cầm tablet**.
  - `CHAR_03_TI_ARRIVAL`: Bản phụ duy nhất có đeo ba lô xanh dương (chỉ dùng cho Cảnh 1–3 khi mới đến làng).
  - `CHAR_04_TU_QA_BASE`: Chị Tư mặc áo dài chàm, đeo kính xanh đậm — **tay KHÔNG cầm kính lúp**.
  - `CHAR_06_GIAM_DOC_BASE`: Giám đốc mặc vest xám than, kính bạc mảnh — **hai tay buông tự nhiên, KHÔNG kẹp tablet vào ngực**.
- Các đạo cụ (`PROP_01_BAN_PHIM`, `PROP_02_SO_DONG`, `PROP_03_TABLET_TI`, `PROP_04_TABLET_GD`, `PROP_05_ONG_NGHE_BA_HAI`, `PROP_06_KINH_LUP_TU_QA`) được tạo thành **ảnh Ingredient riêng biệt trên nền `#E5DDD3`**.

### 1.3. Quy tắc phân bổ 3 ô Ingredients trên Google Flow cho từng loại Shot
Mỗi shot trong kịch bản sản xuất phải khai báo rõ 3 ô Ingredients nào được nạp vào Flow:

| Loại cảnh quay | Ingredient Ô 1 | Ingredient Ô 2 | Ingredient Ô 3 |
|---|---|---|---|
| **Cảnh đơn 1 nhân vật + bối cảnh** | `CHAR_X` (Nhân vật) | `SET_Y` (Bối cảnh chuẩn) | `PROP_Z` (Đạo cụ nếu có tương tác) |
| **Cảnh đối thoại 2 nhân vật** | `CHAR_A` (Người trái) | `CHAR_B` (Người phải) | `SET_Y` (Bối cảnh chuẩn) |
| **Cận cảnh tay + đạo cụ (Insert B-Roll)** | `PROP_Z` (Đạo cụ chính) | `CHAR_X` (Để giữ đúng màu tay áo!) | `SET_Y` (Để giữ đúng màu mặt bàn/ánh sáng!) |
| **Cảnh đám đông (>2 nhân vật)** | Sinh 1 ảnh tĩnh 16:9 hoàn chỉnh bằng **Imagen trong Flow** trước (kiểm tra đúng mặt từng người), sau đó chuyển sang chế độ **Frames to Video** (dùng ảnh đó làm **First Frame**) thay vì nhồi >3 người vào Ingredients! | — | — |

> **MẸO VÀNG KHI CẢNH CÓ 3–5 NHÂN VẬT (như Cảnh 8 Bữa cơm tối hoặc Cảnh 11 Sân đình):** Không bao giờ dùng Text-to-Video trần cho cảnh đông người! Hãy ghép hoặc sinh **Keyframe tĩnh đầu cảnh (Start Frame)** kiểm duyệt kỹ trang phục từng người, rồi dùng **Frames to Video** để diễn hoạt chuyển động nhẹ. Cảnh quay sẽ đồng nhất 100% không bao giờ bị trộn quần áo người này sang người kia!

---

## GIAI ĐOẠN 2. KIẾN TRÚC PROMPT 6 TẦNG TRÊN GOOGLE FLOW

Mọi prompt tiếng Anh đưa vào Google Flow bắt buộc ghép theo đúng **công thức 6 khối cố định** theo thứ tự ưu tiên từ trên xuống:

```text
[1. GLOBAL VOXEL STYLE LOCK]
+ [2. SHOT SIZE, CAMERA ANGLE & MOVEMENT]
+ [3. SUBJECT(S) VERBATIM ANCHOR BLOCK + SCREEN POSITION (LEFT/RIGHT)]
+ [4. PHYSICAL ACTION + MOUTH/DIALOGUE SYNC MODE]
+ [5. ENVIRONMENT SET LOCK + LIGHTING & TIME OF DAY]
+ [6. HARD NEGATIVE CONSTRAINTS]
```

### Khối 1 — Global Voxel Style Lock (Dán NGUYÊN VĂN 100% ở đầu mọi prompt)
```text
Stylized 3D micro-beveled voxel animation, cohesive miniature craft-village aesthetic, uniform medium-fine cubic voxel construction with softly chamfered edges, matte PBT keycap-plastic surface texture, unified stylized blocky-rounded eyes with warm dark-brown square-rounded pupils across all characters, warm cinematic global illumination, 16:9 widescreen composition, shallow theatrical depth of field.
```

### Khối 4 — Ba Chế Độ Khoá Khẩu Hình (Mouth Sync Modes — BẮT BUỘC CHỌN 1 TRONG 3)
Vì lời thoại tiếng Việt được sinh từ ElevenLabs, nếu không khoá miệng nhân vật trên Google Flow, nhân vật sẽ mấp máy miệng loạn xạ khi đang im lặng hoặc ngậm chặt miệng khi đang nói. Mỗi shot bắt buộc gắn đúng 1 trong 3 nhãn sau:

1. **`[MODE A — ON-SCREEN SPEAKING]` (Dùng cho tối đa 35–40% số shot đối thoại trực diện):**
   - Cụm từ bắt buộc trong prompt: `speaking naturally in measured phrases with expressive eyebrows and subtle head nods, clear rhythmic mouth movement matching calm/animated conversation, listener keeps mouth closed.`
   - Khi dựng NLE: Tắt hoàn toàn track tiếng nói rác do Veo tự sinh, đặt file thoại tiếng Việt của ElevenLabs khớp đúng điểm mở miệng đầu tiên (có thể chạy thêm lớp Wav2Lip / Sync.so nhẹ nếu cận mặt dài trên 5 giây, nhưng với mặt khối voxel cách điệu thì chỉ cần khớp điểm mở – khép đầu cuối câu là mắt người thấy tự nhiên 100%!).
2. **`[MODE B — CUTAWAY / OTS / HANDS-IN-ACTION]` (Dùng cho 45–50% thời lượng thoại — Bí quyết điện ảnh chuyên nghiệp):**
   - Trong lúc nhân vật đang nói, máy quay cắt sang: **cận cảnh bàn tay gõ phím cơ / vặn tua vít / soi mạch, góc quay qua vai (Over-The-Shoulder) nhìn từ sau gáy người nói sang gương mặt lắng nghe của người đối diện, hoặc toàn cảnh hành động**.
   - Cụm từ bắt buộc cho người nghe trong khung hình: `mouth closed, listening intently, subtle eye movement and micro-expression.`
   - Ưu điểm: Nhịp phim sinh động như phim chiếu rạp, khoe được chi tiết nghề thủ công, và **triệt tiêu 100% lỗi lệch khẩu hình tiếng Việt**!
3. **`[MODE C — NARRATOR / SILENT BEAT]` (Dùng cho 100% các đoạn có giọng `DẪN` hoặc khoảng lặng):**
   - Cụm từ bắt buộc trong prompt: `mouth completely closed, no speaking, silent expressive acting through posture and eyes only.`

### Khối 6 — Hard Negative Constraints (Dán ở cuối mọi prompt)
```text
No readable text, no letters, no numbers, no watermarks, no subtitles, no blurry sidebars, no realistic human skin pores, no glossy Pixar spheres for eyes, no morphing clothes, no extra fingers, no modern smartphones unless specified.
```

---

## GIAI ĐOẠN 3. KỶ LUẬT DỰNG NỐI LIỀN MẠCH TRONG SCENEBUILDER (CONTINUITY & 180° RULE)

1. **Quy tắc Trục 180 Độ (180-Degree Axis Lock):**
   - Trong một cuộc hội thoại (ví dụ Cảnh 3 và Cảnh 12), khoá cứng vị trí từ đầu cảnh: **Ông Cả Bàn luôn ở nửa TRÁI khung hình nhìn sang PHẢI; Tí hoặc Giám Đốc luôn ở nửa PHẢI khung hình nhìn sang TRÁI**. Không bao giờ đảo trái–phải giữa chừng làm khán giả rối mắt!
2. **Kỹ thuật Chaining "Save Last Frame → First Frame" trong Scenebuilder:**
   - Khi một hành động kéo dài qua 2–3 shot liên tiếp tại cùng một góc máy (ví dụ Cảnh 15 Cụ Tổ Server đứng im → ổ cứng rít → đèn chớp mã lỗi → tắt về nhịp cũ):
     - Sinh Shot 15A bằng **Ingredients to Video**.
     - Mở trong **Scenebuilder**, tua đến khung hình đẹp cuối cùng trước khi chuyển động bị đuối, bấm **Save Frame** (hoặc dùng tính năng **Extend / Jump To**).
     - Đưa Frame vừa lưu làm **Starting Frame** của Shot 15B! Ánh sáng, vị trí nén hương, mảng rêu trên Cụ Tổ sẽ khớp nối liền 100% không giật một pixel nào!
3. **Quy tắc Thời lượng Shot:**
   - Không cắt shot dài quá 7 giây nếu chỉ có nhân vật đứng yên. Trung bình **3.5 – 6.0 giây/shot** cho cảnh hội thoại, **6.0 – 8.0 giây/shot** cho cảnh thiết lập bối cảnh (Establishing Shot) và cao trào cảm xúc.

---

## GIAI ĐOẠN 4. QUY TRÌNH THU ÂM & KHOÁ GIỌNG ELEVENLABS

### 4.1. Lựa chọn Model & Cấu hình Thông số Khoá Cứng theo từng Nhân vật
Sử dụng danh sách `voice_id` đã chốt trong `casting_locked.json`, nhưng bắt buộc áp dụng **bảng thông số chuyên biệt cho hoạt hình** (thay vì để mặc định 50/75/0 khiến mọi giọng đều đều như đọc tin tức):
- **Model khuyến nghị:**
  - **Ưu tiên 1 — `eleven_v3`:** Khi cần diễn xuất cảm xúc mạnh, thở dài, ngập ngừng, cười nhẹ bằng thẻ `[...]` đặt đầu câu (lưu ý: luôn nghe kiểm tra tránh đọc thành tiếng thẻ trong một số câu ngắn).
  - **Ưu tiên 2 — `eleven_multilingual_v2`:** Khi cần độ ổn định âm sắc tiếng Việt Bắc/Nam cao nhất cho các đoạn `DẪN` dài và lời thoại ngắn đanh gọn của Ông Cả Bàn (không dùng thẻ ngoặc vuông ở model v2, điều tiết nhịp hoàn toàn bằng dấu câu `...`, `—`, dấu chấm ngắt câu).

| Vai diễn | Voice Name & ID Đã Khoá | Giọng vùng miền & Lý giải cốt truyện | Stability | Similarity | Style | Speed | Khẩu khí diễn xuất |
|---|---|---|---|---|---|---|---|
| **DẪN (Narrator)** | Nhật Phong (`6adFm46eyy74snVn6YrT`) | Bắc chuẩn, trẻ, kể chuyện ấm | `0.58` | `0.80` | `0.15` | `0.97` | Điềm đạm, hóm hỉnh nhẹ, ngắt nhịp rõ, không gằn giọng bi luỵ |
| **Ông Cả Bàn** | Ngoc Ngan (`qLk6yIwQI3GT5JfYLzBU`) | Bắc trầm cổ điển, 78 tuổi | `0.62` | `0.85` | `0.10` | `0.90` | Chậm, đanh gọn, mỗi câu dứt như gõ phím Enter, không cảm thán thừa |
| **Bà Hai Rì Bớt** | An (`Q7XJO40lrbzqrkrnlA7V`) | Bắc ấm, hoạt bát, 72 tuổi | `0.42` | `0.80` | `0.28` | `1.05` | Nhanh nhẹn, xởi lởi, giàu ngữ điệu lên xuống như bà ngoại quê |
| **Tí Prompt** | Hao (`M0rVwr32hdQ5UXpkI3ni`) | **Nam Bộ** (lớn lên ở Nam Sài Gòn) | `0.40` | `0.78` | `0.30` | `1.08` | Lanh chanh, nhịp nhanh, hay lên giọng cuối câu (`nghen`, `hả ông`, `đâu có`) |
| **Chị Tư QA** | Tu QA Design 1 (`RCJLdiuZAkrzo3PTdQZ7`) | Bắc Hà Nội sắc sảo, 45 tuổi | `0.52` | `0.84` | `0.20` | `0.98` | Chuẩn xác, rành mạch, hơi nghiêm nhưng ấm ở cuối câu |
| **Anh Sáu Triển Khai** | Trung Dương (`Ihm6MB7Bh5nmpvzsvw4o`) | Bắc mộc mạc, khoẻ, 38 tuổi | `0.55` | `0.82` | `0.15` | `1.00` | Thật thà, gọn gàng, nói như người đang làm việc tay chân |
| **Giám Đốc Số Hoá** | Đặng Tùng Duy (`3VnrjnYrskPMDsapTr8X`) | Bắc hành chính chuẩn mực, 50 tuổi | `0.68` | `0.85` | `0.08` | `0.95` | Cực kỳ lịch sự, êm ái, đều đặn như văn bản pháp quy — càng êm càng sức nặng |

> **Lưu ý kiểm chứng giọng Tí Prompt (`Hao`):** Vì `Hao` là giọng thanh niên ấm, nếu khi ghép vào hình cậu bé 12 tuổi thấy giọng hơi "già" trước tuổi, trong hậu kỳ DAW chỉ cần nâng nhẹ **Formant Shift `+1.2` đến `+1.8` semitones** (giữ nguyên tốc độ, KHÔNG tăng pitch thô kiểu chuột sóc!) hoặc tạo 1 bản **ElevenLabs Voice Design riêng cho bé trai miền Nam 12 tuổi** theo đúng chuẩn đã làm rất thành công với ghế `Tu QA – Design 1`.

### 4.2. Kỷ luật Chuẩn Hoá Văn Bản Tiếng Việt trước khi đưa vào TTS
1. **100% con số và ký hiệu viết thành chữ tiếng Việt đọc chuẩn:**
   - `2075` → `hai nghìn không trăm bảy mươi lăm` (đối với nhân vật miền Bắc) / `hai ngàn không trăm bảy mươi lăm` (đối với Tí miền Nam!).
   - `100 ngày` → `một trăm ngày`; `3%` → `ba phần trăm`; `60 năm` → `sáu mươi năm`.
2. **Từ tiếng Anh chuyên ngành IT phải phiên âm hoặc viết cách đọc thống nhất:**
   - Tránh viết lẫn `Wi-Fi` / `wifi` lúc đọc Anh lúc đọc Việt → thống nhất viết `oai-phai` (trong file nạp TTS) và giữ `Wi-Fi` trong file phụ đề SRT!
   - Tương tự: `prompt` → `pờ-rom` (nếu TTS đọc vấp) hoặc kiểm tra phát âm mẫu trước; `server` → `sơ-vơ`; `code` → `cốt`. **Luôn tách 2 cột hoặc 2 bản: Bản Kịch Bản Đọc/SRT chuẩn chính tả & Bản Chuẩn Hoá Phonetic cho ElevenLabs!**
3. **Kiểm tra mẫu vàng đầu ca (Golden Reference Check):**
   - Trước mỗi buổi sinh thoại cho tập mới, mở lại file mẫu chuẩn 5 giây của từng nhân vật ở Tập 01 để so tai ngay lập tức, chống hiện tượng trôi giọng (voice drift) giữa các lần sinh.

### 4.3. Hậu kỳ Âm thanh Đồng Nhất Không Gian (Acoustic Glue)
Tại sao ghép các file ElevenLabs rời vào video thường nghe "rời rạc như đọc phòng thu"? Vì thiếu **Room Tone (âm nền không gian)** và **EQ/Reverb đồng bộ bối cảnh**!
- Đặt một lớp **Ambience xuyên suốt từng cảnh** ở mức `-32 dBFS` đến `-28 dBFS`:
  - Ngoài hiên/đường làng: tiếng gió bãi sông Hồng + tiếng lách cách phím cơ xa xa (nhịp ngẫu nhiên của người làm việc thật, KHÔNG đều như máy khâu!).
  - Trong đình làng: tiếng quạt tản nhiệt trầm ấm (`120Hz hum`) của Cụ Tổ Server + tiếng lửa hương cháy lép bép khẽ.
  - Đêm nhà Ông Cả: tiếng dế ngoài vườn + tiếng đèn dầu cháy nhẹ.
- Áp chung một **Convolution Reverb nhẹ theo không gian** (gian nhà gỗ / sân đình mở) lên toàn bộ các nhân vật đứng chung cảnh đó, rồi nén tổng thể đạt chuẩn **`-14 LUFS`, True Peak `-1.0 dBTP`**. File phụ đề xuất riêng `.srt` chuẩn UTF-8 (tuyệt đối không burn-in chữ đè lên hình 3D gốc).

---

## GIAI ĐOẠN 5. BẢNG KIỂM ĐỊNH CHẤT LƯỢNG 15 ĐIỂM (HARD QA GATE)

Trước khi chốt bất kỳ cảnh hay tập phim nào, bắt buộc tích đủ 15 mục sau:

- [ ] **1. Nền tham chiếu:** Không dùng bất kỳ ảnh Ingredient nào có dải mờ hai bên (blurred pillarbox).
- [ ] **2. Đồng nhất mắt Voxel:** Cả người lớn và Tí trong cùng cảnh đều có cùng kiểu mắt voxel bo góc nâu ấm (không lẫn mắt chấm 2 pixel với nhãn cầu bóng Pixar).
- [ ] **3. Trang phục toàn thân:** Đúng màu áo, quần và giày/dép của nhân vật theo Thẻ Khoá Bible V2 (Tí quần xám giày đen; Ông Cả áo xanh teal có râu bạc, quần xám than, dép nâu...).
- [ ] **4. Kiểm soát đạo cụ rời:** Không xuất hiện ba lô của Tí, kính lúp của Chị Tư hay tablet của Giám Đốc ở những cảnh nhân vật đã cất đạo cụ.
- [ ] **5. Màn hình Tablet của Tí:** Từ cuối Cảnh 7 trở đi màn hình phải **tắt đen hoàn toàn** (cấm tự phát sáng xanh lại ở Cảnh 8–15!).
- [ ] **6. Chữ trong khung hình:** 0 chữ cái/con số đọc được trên biển cổng làng, băng rôn, màn hình, lá bùa hay văn bản giấy (chỉ dùng ký hiệu pixel/hình khối trừu tượng).
- [ ] **7. Khẩu hình (Mouth Sync):** Không có nhân vật nào mấp máy miệng khi đang phát giọng `DẪN`, và không ai ngậm chặt miệng khi góc máy đang cận mặt họ nói.
- [ ] **8. Trục 180 độ:** Hai nhân vật đối thoại giữ đúng hướng nhìn đối diện nhau xuyên suốt cảnh.
- [ ] **9. Logic sóng & ranh giới:** Không có xe tự hành hay thiết bị kết nối đám mây nào hoạt động được bên trong Vòm Lưới Đồng Cổng Làng.
- [ ] **10. Logic nghề IT:** Không có cảnh dân làng gõ phím đồng diễn như đánh trống hay soi lỗi cú pháp trên màn hình bằng kính lúp một cách phi lý.
- [ ] **11. Khớp phương ngữ:** Lời thoại Tí dùng đúng từ vựng & nhịp điệu miền Nam (khớp giọng `Hao`), lời thoại dân làng dùng đúng phương ngữ Bắc Bộ ấm áp.
- [ ] **12. Tiết chế `DẪN`:** Giọng dẫn chuyện chiếm dưới 20% tổng thời lượng, không giải thích lại những gì hình ảnh đã thể hiện rõ.
- [ ] **13. Không ma thuật hoá:** Mọi biểu hiện của Cụ Tổ Server đều có nguyên nhân vật lý/điện tử rõ ràng.
- [ ] **14. Đối chiếu Sổ Cái Liên Tục:** Vị trí Sổ Dòng, Văn bản 100 ngày, tình trạng cầu chì, pin tablet và số ngày còn lại khớp 100% đầu–cuối tập.
- [ ] **15. Chuẩn kỹ thuật xuất bản:** Video 16:9 1080p đồng nhất màu sắc, âm thanh `-14 LUFS` có Room Tone nối mượt, kèm file `.srt` riêng không lỗi chính tả.
