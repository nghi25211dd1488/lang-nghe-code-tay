# BIBLE SERI V3.0 (BẢN KHOÁ ĐA GÓC MÁY 360° & MỞ RỘNG DÀN NHÂN VẬT)
## Seri Hoạt Hình 3D Micro-Beveled Voxel: "LÀNG NGHỀ CODE TAY"

> **TIÊU CHUẨN TỐI CAO V3.0:**
> 1. Khoá cứng **100% chi tiết nhân vật ở cả 4 góc nhìn (Trước, Chếch 3/4, Ngang, Sau lưng OTS)**, kèm **chiều cao chính xác bằng cm**, **mã màu HEX cố định**, **thói quen diễn xuất vi mô (micro-acting)** và **từ điển khẩu khí riêng biệt**.
> 2. Khoá thêm **4 Nhân vật Phụ Xuyên Suốt (`CHAR_08` → `CHAR_11`)** để các cảnh sinh hoạt làng, mâu thuẫn đi–ở của lớp thợ trẻ, chuyến về làng của mẹ Tí và tập Vlogger đều có nhân vật đồng nhất xuyên suốt 10 tập — chấm dứt hoàn toàn việc sinh quần chúng ngẫu nhiên lệch phong cách!

---

## PHẦN 1. BẢNG TỶ LỆ CHIỀU CAO & BẢNG MÃ MÀU HEX KHOÁ CỨNG TOÀN DÀN VAI

### 1.1. Thước đo Tỷ lệ Chiều cao & Tỷ lệ Đầu:Thân (Bắt buộc đối chiếu khi đứng chung khung hình)

| Mã Nhân Vật | Tên Nhân Vật | Tuổi (Năm 2075) | Chiều cao quy đổi | Tỷ lệ Đầu : Thân | So sánh trực quan khi đứng cạnh nhau |
|---|---|---|---|---|---|
| `CHAR_05` | **Anh Sáu Triển Khai** | 38 tuổi | `175 cm` | `1 : 4.6` | Cao lớn, vai rộng nhất làng |
| `CHAR_06` | **Giám Đốc Trần Đức Khải** | 50 tuổi | `173 cm` | `1 : 4.5` | Cao ngang ngửa Anh Sáu nhưng dáng mảnh thẳng tắp |
| `CHAR_09` | **Thợ trẻ Nam** *(Phụ cố định)* | 27 tuổi | `170 cm` | `1 : 4.5` | Thấp hơn Anh Sáu nửa trán, dáng hơi gầy thư sinh |
| `CHAR_11` | **Vlogger Khoa "Đồ Hiếm"** *(Phụ)* | 24 tuổi | `169 cm` | `1 : 4.5` | Dáng nhanh nhẹn năng động, tóc dựng hiện đại |
| `CHAR_01` | **Ông Cả Bàn** | 78 tuổi | `167 cm` *(tính cả búi tóc)* | `1 : 4.4` | Lưng thẳng, đỉnh búi tóc ngang mắt Anh Sáu |
| `CHAR_10` | **Bác Mão Gác Cổng** *(Phụ cố định)* | 68 tuổi | `163 cm` | `1 : 4.3` | Lưng hơi khòm nhẹ, thấp hơn Ông Cả 4 phân |
| `CHAR_08` | **Kỹ sư Minh (Mẹ Tí)** *(Phụ cố định)* | 39 tuổi | `162 cm` | `1 : 4.5` | Cao bằng Chị Tư QA, nét mặt giống Ông Cả Bàn |
| `CHAR_04` | **Chị Tư QA** | 45 tuổi | `161 cm` | `1 : 4.4` | Thon gọn, đứng thẳng ngang vai Giám Đốc Khải |
| `CHAR_02` | **Bà Hai Rì Bớt** | 72 tuổi | `153 cm` | `1 : 4.2` | Nhỏ nhắn tròn trịa, đứng tới cằm Ông Cả Bàn |
| `CHAR_03` | **Tí Prompt (Lê Minh Trí)** | 12 tuổi | `142 cm` | `1 : 3.6` | **Đỉnh đầu chỉ đứng ngang ngực Ông Cả Bàn / dưới vai Chị Tư!** |
| `CHAR_07` | **Cụ Tổ Server** *(Trên bệ gỗ)* | 59–60 năm | `215 cm` *(gồm bệ thờ `75cm` + tháp máy `140cm`)* | Khối chữ nhật đôi | Cao sừng sững quá đầu Ông Cả khi đứng khấn phía trước |

### 1.2. Bảng Mã Màu Nhận Diện Nhân Vật (Color Script Lock — Cấm trùng màu giữa các nhân vật!)
Mỗi nhân vật sở hữu một dải màu chủ đạo riêng biệt để dù quay toàn cảnh xa 50 mét khán giả vẫn nhận ra ngay lập tức:
- **Ông Cả Bàn:** Xanh ngọc cổ vịt trầm (`#1F6E6C`) + Mây vàng đồng (`#D9A441`) + Gọng kính đỏ son (`#C8372D`) + Quần xám than (`#2F3236`).
- **Bà Hai Rì Bớt:** Tím mận chín (`#683278`) + Hoa thêu hồng phấn/xanh cốm (`#F08CA2` / `#88C478`) + Trâm hoa đỏ (`#D63329`).
- **Tí Prompt:** Cam quýt tươi (`#F26E22`) + Ba lô xanh cô-ban (`#2358A6`) + Quần xám đá (`#5D6770`) + Giày đen mờ (`#1E2022`).
- **Chị Tư QA:** Xanh chàm đậm (`#203864`) + Viền hình học xanh lam nhạt (`#7DA4C9`) + Gọng kính xanh đen (`#162645`) + Đồng thau (`#C59B38`).
- **Anh Sáu Triển Khai:** Nâu đất lao động (`#845634`) + Thun trắng ngà (`#EDEAE4`) + Quần nâu sẫm (`#453021`) + Cáp đen sọc vàng (`#F0B429`).
- **Giám Đốc Khải:** Xám than chì sắc lạnh (`#33363B`) + Sơ mi trắng lạnh (`#F5F7FA`) + Cà vạt & Gọng kính bạc (`#B8C0C8`) + Đen obsidian (`#121316`).
- **Mẹ Tí (Kỹ sư Minh):** Áo khoác trench-coat kem cát đô thị (`#D6CBB8`) mặc ngoài áo cổ lọ xanh rêu đậm (`#2C4C49` — sắc xanh di truyền từ áo Ông Cả!).
- **Thợ trẻ Nam:** Áo sơ mi vải thô màu xanh rêu nhạt xắn tay (`#6B7F66`) + tạp dề da bò nhạt trước bụng (`#A67C52`).
- **Bác Mão Gác Cổng:** Áo bà ba nâu gụ truyền thống (`#593825`) + mũ cối/nón lá treo hiên gác cổng + khăn rằn vắt vai.

---

## PHẦN 2. HỒ SƠ KHOÁ 360° CỦA 7 NHÂN VẬT CHÍNH (TRƯỚC + SAU LƯNG OTS + DIỄN XUẤT VI MÔ)

### 2.1. ÔNG CẢ BÀN (`CHAR_01_ONG_CA_BAN` — 78 tuổi, sinh năm 1997)
- **Niên biểu khớp tuyệt đối:** Năm 2016 (19 tuổi) theo cha dựng Làng Code Tay và lắp đặt Cụ Tổ Server. Năm 2036 (39 tuổi) sinh con gái duy nhất Lê Thị Minh. Năm 2060 con gái rời làng vào Nam Sài Gòn.
- **Khoá Mặt Trước & Nghiêng (`ANCHOR_ONG_CA_BAN`):**
  `Ong Ca Ban (an elderly 78-year-old slender Vietnamese voxel craftsman, 167cm tall, silver-white hair in a neat small topknot tied with a dark grey band, short neat silver-white mustache and trimmed goatee, thick round red-framed voxel glasses, blocky-rounded dark-brown eyes, wearing a calf-length teal-green traditional mandarin-collar tunic with voxelized gold cloud trim on wide cuffs and lower hem, tied teal sash on right hip, dark charcoal cropped loose trousers, and brown woven voxel sandals)`
- **Khoá Góc Sau Lưng khi quay Qua Vai (`OTS_BACK_ONG_CA_BAN`):**
  - Đỉnh đầu thấy rõ búi tóc bạc nhỏ gọn buộc dây xám đen; phần gáy tóc bạc cắt gọn lộ cổ áo đứng xanh teal thêu viền chỉ vàng hạt voxel; lưng áo xanh teal phẳng phiu **KHÔNG có hình thêu rồng phượng sau lưng** (tránh AI tự bịa hình rồng Trung Hoa sau lưng áo!).
- **Diễn xuất vi mô & Nét hài ngầm (Deadpan Comedy):**
  - Không bao giờ cười ha hả; khi hài lòng chỉ khẽ nhếch 1 bên ria mép bạc nửa giây rồi nghiêm mặt lại ngay.
  - Thói quen cơ thể: Trước khi nói câu quan trọng thường đặt ngón trỏ gõ nhẹ đúng 1 nhịp *cạch* lên mặt bàn gỗ như bấm phím `;` kết thúc câu lệnh; sáng sớm trời lạnh hay lặng lẽ xoa nhẹ khớp ngón áp út tay trái (chi tiết phục bút cho cao trào chuột rút tay ở Tập 09!).
  - Nét hài đặc trưng: Trả lời câu hỏi dài ngoằng của Tí bằng 2–4 chữ tỉnh bơ làm đối phương đứng hình.

---

### 2.2. BÀ HAI RÌ BỚT (`CHAR_02_BA_HAI` — 72 tuổi, sinh năm 2003)
- **Khoá Mặt Trước & Nghiêng (`ANCHOR_BA_HAI`):**
  `Ba Hai (a petite cheerful 72-year-old Vietnamese voxel woman, 153cm tall, silver-grey hair neatly coiled into a high round bun pinned on the right side with a small red five-voxel flower pin, round kindly face without glasses, blocky-rounded dark-brown eyes, wearing a deep plum-purple traditional tunic and matching purple trousers with voxelized pastel floral trim along front panels, cuffs, and ankles, a chunky colorful wooden-bead voxel necklace, and black voxel clogs with tiny red studs)`
- **Khoá Góc Sau Lưng (`OTS_BACK_BA_HAI`):**
  - Búi tóc xám bạc tròn đầy cài bông hoa 5 hạt voxel đỏ bên phải búi tóc; vòng hạt gỗ nhiều màu ôm quanh gáy áo tím mận; lưng áo tím trơn sạch sẽ, gấu quần tím thêu hoa nhỏ trên đôi guốc đen.
- **Diễn xuất vi mô & Mảng miếng hài (Running Gag):**
  - Luôn gọi mọi linh kiện máy tính bằng tên bộ phận cơ thể người (*"gan mật con nguồn"*, *"cuống phổi cái quạt"*, *"trái tim thạch anh"*).
  - Mảng hài cố định: Cứ hễ ai cãi lý hay lười biếng là bà nhét ngay một món đồ nghề (tua vít, cuộn băng keo điện, chổi quét bụi lông gà) vào tay người đó bắt giữ hộ rồi mới chịu nói tiếp!

---

### 2.3. TÍ PROMPT — LÊ MINH TRÍ (`CHAR_03_TI_PROMPT` — 12 tuổi, sinh năm 2063)
- **Khoá Mặt Trước & Nghiêng (`ANCHOR_TI_BASE`):**
  `Ti (a lively 12-year-old Vietnamese voxel boy, shorter child stature 142cm head-to-body ratio 1:3.6, round expressive face, straight jet-black bowl-cut hair, unified blocky-rounded dark-brown eyes, wearing a bright tangerine-orange pullover voxel hoodie with front kangaroo pocket, slate-grey straight cargo trousers, and chunky matte-black voxel sneakers)` *(Thêm `wearing a cobalt-blue voxel school backpack` riêng ở Cảnh 1–3 Tập 01 và cảnh mở đầu Tập 09).*
- **Khoá Góc Sau Lưng (`OTS_BACK_TI`):**
  - Mái tóc đen cắt bát úp tròn gọn gáy; mũ trùm (hood) màu cam quýt xếp gọn gàng sau cổ áo hoodie (không đội trùm lên đầu trừ khi trời mưa ở Tập 09!).
- **Diễn xuất vi mô & Mảng miếng hài xuyên suốt 10 tập:**
  - **Phản xạ quen miệng "Gọi Tổng Đài":** Ở Tập 1–4, hễ gặp việc khó (muỗi đốt, củi ướt không cháy, quên đường, đứt dây diều) là Tí buột miệng nói lớn *"Tổng Đài ơi, bật chế độ..."* rồi thấy cả làng quay lại nhìn thì quê độ tự lấy hai tay bụm miệng cười trừ! Tần suất câu buột miệng này **giảm dần từ 4 lần (Tập 1) → 2 lần (Tập 3) → 1 lần (Tập 5) → 0 lần từ Tập 7 trở đi** (thước đo trưởng thành cực kỳ tinh tế!).
  - Vật bất ly thân mới từ cuối Tập 01: **Cây bút chì gỗ cũ sơn vàng mòn vẹt đầu tẩy** (của mẹ Tí hồi nhỏ đưa cho ở sân bay) cài sau vành tai phải hoặc dắt túi trước áo hoodie từ Tập 02 trở đi!

---

### 2.4. CHỊ TƯ QA (`CHAR_04_TU_QA` — 45 tuổi, 20 năm làm kiểm định)
- **Khoá Mặt Trước & Nghiêng (`ANCHOR_TU_QA`):**
  `Chi Tu QA (a poised 45-year-old Vietnamese voxel woman, 161cm tall, neat black hair parted left and tied in a tidy low ponytail at the nape, thick round dark-navy voxel glasses, blocky-rounded dark-brown eyes, wearing a tailored indigo-blue modernized traditional tunic with brass collar studs and light-slate-blue geometric voxel trim along front panel, cuffs, and hem, matching indigo wide-leg trousers, and dark indigo voxel slip-on shoes)`
- **Khoá Góc Sau Lưng (`OTS_BACK_TU_QA`):**
  - Đuôi tóc đen buộc thấp gọn gàng bằng dây vải chàm ngay hõm gáy, dài vừa chạm bả vai trên nền lưng áo dài xanh chàm phẳng phiu.
- **Diễn xuất vi mô & Mảng miếng hài:**
  - Khi phát hiện lỗi trong code hoặc lời nói dối của người đối diện, chị không nói ngay mà dùng ngón giữa **đẩy nhẹ sống kính xanh đậm lên 2 milimét**, nghiêng đầu nhìn im lặng 2 giây khiến các anh thợ trong làng (kể cả Anh Sáu to con!) đều tự động đổ mồ hôi hột khai thật!
  - Mọi nhận xét kỹ thuật đều quy ra ẩm thực Bắc Bộ (*"Code chưa chín tới, ăn vào đau bụng"*, *"Hàm khử nhiễu này nêm nhạt như nước ốc"*).

---

### 2.5. ANH SÁU TRIỂN KHAI (`CHAR_05_ANH_SAU` — 38 tuổi)
- **Khoá Mặt Trước & Nghiêng (`ANCHOR_ANH_SAU`):**
  `Anh Sau (a sturdy 38-year-old Vietnamese voxel technician, 175cm tall broad-shouldered build, sun-tanned warm skin, short cropped black hair, neat light jaw stubble, blocky-rounded dark-brown eyes, wearing an earthy-brown canvas work jacket over a clean white crew-neck t-shirt, dark brown utility trousers, sturdy brown work boots, a leather tool belt with voxel pliers and coiled black-and-yellow cable on left hip, and a tan canvas crossbody bag)`
- **Khoá Góc Sau Lưng (`OTS_BACK_ANH_SAU`):**
  - Tóc đen cắt ngắn cao gáy khoẻ khoắn, dây túi vải bố màu cát vắt chéo từ vai phải xuống hông trái trên nền lưng áo khoác lao động nâu đất, cuộn dây cáp đen-vàng lấp ló bên hông trái.
- **Diễn xuất vi mô & Nét duyên hài:**
  - Tuy to cao cơ bắp nhất làng và không sợ bão lũ hay leo cột điện 15 mét, nhưng lại **cực kỳ nể (và hơi khớp nhẹ!) mỗi khi Chị Tư QA đẩy gọng kính kiểm tra biên bản bàn giao của anh**.
  - Đặt tên cho chiếc xe đạp thồ sắt của mình là **"Con Ngựa Bus 8-Bit"** (vì giỏ xe chia đúng 8 ngăn đựng hộp vi mạch chống sốc!).

---

### 2.6. GIÁM ĐỐC SỐ HOÁ — TRẦN ĐỨC KHẢI (`CHAR_06_GIAM_DOC` — 50 tuổi)
- **Khoá Mặt Trước & Nghiêng (`ANCHOR_GIAM_DOC`):**
  `Giam Doc So Hoa (a composed 50-year-old Vietnamese voxel senior official, 173cm trim upright build, slicked-back black hair with distinguished silver-grey temples, neat light jaw stubble, thin rectangular silver-framed voxel glasses, blocky-rounded dark-brown eyes, wearing an immaculate tailored charcoal-grey suit over a crisp white shirt and pale-silver tie, matching charcoal trousers, and sleek black dress shoes)`
- **Khoá Góc Sau Lưng (`OTS_BACK_GIAM_DOC`):**
  - Tóc đen chải mượt ra sau ôm gọn gáy với hai mảng tóc bạc rõ nét ở hai bên mai thái dương; vai áo vest xám than vuông vức không một nếp nhăn.
- **Diễn xuất vi mô & Chiều sâu tâm lý:**
  - Càng gặp sự phản kháng gay gắt, giọng ông càng nhỏ nhẹ, điềm tĩnh hơn.
  - Chi tiết đắt giá (hé lộ dần ở Tập 6 & Tập 9): Khi không có mặt cấp dưới đi cùng, ông có thói quen vô thức **dùng ngón cái miết nhẹ lên vết sẹo bỏng mỏ hàn cũ xíu ở đốt ngón trỏ tay phải** — dấu vết chứng tỏ thời sinh viên 30 năm trước, chính ông cũng từng là một cậu học trò mê hàn mạch thủ công trước khi tin tuyệt đối vào sự hoàn hảo của Tổng Đài!

---

### 2.7. CỤ TỔ SERVER (`CHAR_07_CU_TO_SERVER` — 60 năm tuổi)
- **Khoá Nguyên Văn (`ANCHOR_CU_TO`):** Giữ chuẩn tháp đôi màu be phủ rêu xanh góc trên, giấy niêm phong đỏ vẽ cổng logic đen bằng pixel, 3 hàng đèn hổ phách ấm mặt trước, màn CRT 9-inch lồi bên hông phải, bó cáp đồng bện sau lưng và lư hương đồng phía trước.
- **Bảng Ngôn Ngữ Ánh Sáng Đèn Hổ Phách (Visual Code xuyên suốt 10 tập):**
  - *Bình thường:* Nhịp thở chậm đều `2 giây sáng — 2 giây mờ` ở cả 3 hàng đèn.
  - *Cảnh báo Watchdog (`Cuối Tập 01`):* Tắt phụt 1s → Đèn tâm nháy `Ngắn-Ngắn-Ngắn-Dài` + Màn CRT phụ loé xanh lá 2s.
  - *Quá nhiệt (`Tập 06`):* Hàng đèn trên cùng chuyển sang cam đỏ nhấp nháy gấp, quạt gió rít cao tần.
  - *Khớp khoá Mã Sáng Lập (`Tập 03, 07, 10`):* Cả 3 hàng đèn chạy đuổi tuần tự từ trái sang phải tạo thành làn sóng ánh sáng vàng ấm như tiếng cười trầm.

---

## PHẦN 3. HỒ SƠ KHOÁ 4 NHÂN VẬT PHỤ CỐ ĐỊNH (`CHAR_08` → `CHAR_11`)

Để không bao giờ xuất hiện nhân vật phụ ngẫu nhiên phá vỡ tính đồng nhất của phim:

### 3.1. KỸ SƯ LÊ THỊ MINH — MẸ CỦA TÍ (`CHAR_08_ME_TI` — 39 tuổi, xuất hiện trực tiếp Tập 08–10, ảnh/giọng Tập 01 & 05)
- **Ngoại hình khoá cứng (`ANCHOR_ME_TI`):**
  `Ky Su Minh (a composed 39-year-old Vietnamese voxel woman, 162cm slender build, shoulder-length straight black voxel hair tucked behind ears with a small silver clip, warm expressive blocky-rounded dark-brown eyes resembling Ong Ca Ban, thin frameless glasses, wearing a modern sand-beige knee-length urban trench coat over a deep forest-teal turtleneck sweater, dark charcoal slim trousers, and ankle boots)`
- **Tính cách & Giọng nói:** Pha trộn nét quyết đoán kiệm lời của Ông Cả Bàn với nhịp sống hiện đại Sài Gòn; bên ngoài cứng rắn gửi con về quê "rèn kỷ luật", thực chất âm thầm tìm cách bảo vệ cha và ngôi làng khỏi cuộc thanh lọc hạ tầng mà cô phát hiện từ bên trong Tổng Đài.

### 3.2. ANH THỢ TRẺ NGUYỄN VĂN NAM (`CHAR_09_THO_TRE_NAM` — 27 tuổi, xuất hiện Tập 01, 04, 06, 09, 10)
- **Vai trò cốt truyện:** Thợ trẻ sáng dạ của làng, vợ mới sinh con đầu lòng nên chật vật kinh tế — đại diện cho **phe dao động có lý chính đáng** trong làng (không phải kẻ phản bội xấu xa!).
- **Ngoại hình khoá cứng (`ANCHOR_THO_TRE_NAM`):**
  `Tho Tre Nam (a lean earnest 27-year-old Vietnamese voxel young craftsman, 170cm tall, slightly tousled short black voxel hair parted middle, worried earnest eyebrows, blocky-rounded dark-brown eyes, wearing a rolled-sleeve sage-green cotton button shirt with a light tan canvas half-apron tied at waist, dark grey work pants, and simple brown canvas shoes)`

### 3.3. BÁC MÃO GÁC CỔNG & ĐÁNH KẺNG (`CHAR_10_BAC_MAO` — 68 tuổi, xuất hiện Tập 01, 02, 04, 08, 09, 10)
- **Vai trò hài hước (Comic Relief phụ):** Người giữ chốt Cổng Làng, giữ sổ ký tên khách ra vào vùng lưới đồng và đánh kẻng báo giờ ăn cơm / báo động bằng... một chiếc vỏ đĩa cứng máy mainframe khổng lồ đời 1980 treo dưới gốc đa kêu *BOONG BOONG* vang khắp làng!
- **Ngoại hình khoá cứng (`ANCHOR_BAC_MAO`):**
  `Bac Mao (a jovial wiry 68-year-old Vietnamese voxel gatekeeper, 163cm slightly stooped build, salt-and-pepper crew-cut voxel hair, bushy white eyebrows, cheerful squinty blocky-rounded dark-brown eyes, missing one side tooth when grinning, wearing a rustic mahogany-brown traditional ba-ba shirt, a black-and-white checkered woven scarf draped around neck, rolled dark-brown trousers, and rubber sandals)`

### 3.4. VLOGGER KHOA "ĐỒ HIẾM" (`CHAR_11_VLOGGER_KHOA` — 24 tuổi, trọng tâm Tập 08 & khách mời Tập 10)
- **Vai trò cốt truyện:** Chàng streamer thành phố lanh lợi chuyên săn "đồ cổ kỳ dị", ban đầu về làng tính quay clip giật tít câu view nhưng sau được cảm hoá và trở thành người lan toả câu chuyện thật của làng ra toàn quốc.
- **Ngoại hình khoá cứng (`ANCHOR_VLOGGER_KHOA`):**
  `Vlogger Khoa (a trendy energetic 24-year-old Vietnamese voxel content creator, 169cm tall, textured spiky black hair with a bleached caramel front streak, blocky-rounded dark-brown eyes, wearing a mint-green oversized streetwear windbreaker with purple shoulder accents over a black tee, beige jogger pants, chunky white-and-mint sneakers, holding a retro-styled handheld offline voxel camcorder)`

---

## PHẦN 4. NỘI DUNG CHÍNH XÁC CỦA "DÒNG ĐẦU TIÊN" (KHOÁ CỨNG GIẢI MÃ 3 MẢNH)

Để Tuyến B (bí ẩn xuyên suốt 10 tập) chặt chẽ như phim trinh thám kỹ thuật, toàn văn đoạn mã + lời chú thích trong `SECTOR_00` của Cụ Tổ Server được khoá cứng ngay từ đầu và chia làm đúng 3 mảnh khôi phục tuần tự:

- **Mảnh #1 (Khôi phục cuối Tập 02 — Header định danh gây chấn động):**
  > `// KERNEL: RED_RIVER_MANUAL_BRAKE_v1.0 (2016)`
  > `// AUTHORS: LE_VAN_BAN (ARCHITECT_01) & NGUYEN_HOANG_SON (TONG_DAI_CORE_FOUNDER)`
  *(Ý nghĩa: Người lập Làng Code Tay — cha của Ông Cả Bàn — và Kiến trúc sư trưởng khai sinh ra chính Tổng Đài vốn là hai người bạn tri kỷ cùng viết đoạn mã này!)*

- **Mảnh #2 (Khôi phục cuối Tập 06 — Cảnh báo lỗi cộng hưởng đám mây):**
  > `// WARNING: KHI MO HINH TU HOC TRUNG TAM VUOT QUA 50 NAM TU TOI UU,`
  > `// NO SE CHON HY SINH VUNG BAI BOI DE BAO VE TRUNG TAM DO THI.`
  > `// TUYET DOI KHONG NOI MANG CHO CUM CONG SO 01-04.`
  *(Ý nghĩa: Dự báo chính xác 100% thảm hoạ thuật toán tối ưu lạnh lùng sẽ xảy ra vào đêm bão Tập 09!)*

- **Mảnh #3 (Khôi phục ở Tập 10 khi lắp phím `ESC` Sáng Lập — Khế ước pháp lý gốc & Thông điệp nhân văn):**
  > `// HIEN PHAP KY THUAT (KHOA BANG MA BAM GOC TRONG NHAN TONG DAI):`
  > `// QUYEN NGAT CUOI CUNG LUON THUOC VE DOI BAN TAY CON NGUOI TAI DINH LANG.`
  > `// "May moc giup con nguoi nho moi thu — tru trach nhiem. Giu lay doi tay."`
  *(Ý nghĩa: Đoạn mã băm chữ ký số này khớp trực tiếp với Hiến pháp Lõi của chính Tổng Đài năm 2016 — buộc hệ thống pháp lý của Giám Đốc Khải phải tự động công nhận quyền bất khả xâm phạm của Làng Code Tay!)*
