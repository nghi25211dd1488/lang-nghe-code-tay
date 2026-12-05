# BÁO CÁO KIỂM TOÁN TOÀN DIỆN DỰ ÁN "LÀNG NGHỀ CODE TAY" (V1 → V2)

Tài liệu này chỉ rõ toàn bộ nguyên nhân gốc rễ khiến bộ tài liệu cũ bị sơ sài, rời rạc, phi logic và khiến video khi dựng lên bị **trôi mặt nhân vật, lệch phong cách 3D, đơ khẩu hình và hổng mạch truyện**, kèm giải pháp khắc phục triệt để trong hệ thống V2.

---

## PHẦN 1. LỖ HỔNG KHOÁ NHÂN VẬT & ĐỒNG NHẤT HÌNH ẢNH (TRÊN 14 ẢNH THAM CHIẾU & BIBLE V1)

### 1.1. Lỗi chí mạng ở thư mục `02 - Ảnh Tham Chiếu/ban-ngang-landscape/`: Viền mờ phóng đại (Blurred Pillarbox)
- **Hiện trạng:** 4/7 file ảnh ngang (`ong-ca-ban.png`, `ba-hai.png`, `ti-prompt.png`, `tu-qa.png`) không phải là ảnh 16:9 thật mà là ảnh dọc 9:16 ghép đè lên hai dải nền mờ phóng to của chính quần áo/đạo cụ nhân vật ở hai bên trái – phải. Ngược lại, `anh-sau.png` và `giam-doc.png` dùng nền studio màu be phẳng, còn `cu-to.png` lại nằm trong nền tối của đình làng.
- **Hệ quả trên Google Flow (Veo):** Khi nạp ảnh có hai dải màu nhoè khổng lồ hai bên vào **Ingredients to Video**, mô hình Veo hiểu nhầm đó là vật thể tiền cảnh mờ (bokeh rèm tím/xanh/cam) hoặc lỗi ống kính, làm hỏng chiều sâu trường ảnh, ám màu sai lên toàn cảnh quay và phá vỡ bố cục 16:9.
- **Khắc phục bắt buộc:** Toàn bộ ảnh Ingredient nhân vật và đạo cụ phải đặt trên **nền studio đơn sắc trung tính phẳng tuyệt đối (`#E5DDD3` hoặc `#DCD6CD`), không viền mờ, không đổ bóng gắt, không lẫn bối cảnh**.

### 1.2. Lệch chuẩn giải phẫu Voxel giữa chính 6 nhân vật con người ("Mỗi người một bộ phim")
Khi đặt 6 ảnh tham chiếu cạnh nhau, có tới **3 hệ quy chiếu mỹ thuật khác nhau** đang xung đột:
1. **Tí Prompt (`ti-prompt.png`):** Phong cách khối LEGO/Crossy Road thô — mắt chỉ là **hai ô vuông đen 2×2 pixel phẳng**, không có lòng trắng tròn, không mí mắt; miệng xếp bậc thang vuông; kích thước hạt voxel rất lớn.
2. **Bà Hai (`ba-hai.png`):** Mắt bậc thang pixel có ô trắng vuông + hai miếng má hồng vuông như đồ chơi gỗ; hạt voxel trung bình.
3. **Ông Cả Bàn, Chị Tư QA, Anh Sáu, Giám Đốc:** Khuôn mặt lại gắn **đôi mắt 3D bán hiện thực kiểu Pixar** (nhãn cầu tròn bóng mượt, tròng mắt tròn có phản quang mềm, mí mắt cong mượt) và môi/râu lún phún vẽ mượt đè lên khối vuông! Đặc biệt ở `ong-ca-ban.png`, thân áo chia ô vuông to như gạch lát nền nhưng hoa văn mây vàng lại vẽ nét cong 2D mềm đè lên mặt khối.
- **Hệ quả khi dựng video:** Khi Tí đứng cạnh Ông Cả Bàn hoặc Giám Đốc trong cùng một khung hình, khán giả lập tức cảm thấy giả và lệch tông vì một bên là nhân vật khối pixel mắt chấm vuông, một bên là đầu người bán hiện thực khắc rãnh vuông.
- **Khắc phục bắt buộc:** Khoá cứng **Một Chuẩn Giải Phẫu Voxel Duy Nhất (Unified Micro-Beveled Voxel Standard)** trong Bible V2: thống nhất kích thước hạt voxel (cỡ 1.5–2cm quy đổi đời thực), thống nhất cấu trúc mắt (mắt khối bo cạnh nhẹ có lòng trắng + tròng nâu ấm vuông bo góc đồng nhất cho cả trẻ em lẫn người lớn), cấm vẽ nét 2D phẳng đè lên khối 3D.

### 1.3. Lỗi "Đạo cụ dán chết vào người" (Baked-in Handheld Props) trong ảnh gốc
- **Hiện trạng:**
  - `ti-prompt.png`: Hai tay cầm chặt chiếc tablet phát sáng xanh trước ngực + đeo chặt ba lô xanh trên lưng.
  - `tu-qa.png`: Tay phải cầm chặt kính lúp đồng giơ trước ngực.
  - `giam-doc.png`: Tay phải kẹp chặt tablet đen vào ngực, tay trái đút túi quần.
  - `anh-sau.png`: Đeo cứng túi vải chéo + thắt lưng kìm búa + cuộn cáp vàng đen ngay cả khi không đi làm.
- **Hệ quả trên Google Flow:** Khi nạp ảnh này làm Ingredient cho cảnh **ăn cơm tối (Cảnh 8)**, **gõ bàn phím bằng hai tay (Cảnh 9)**, **nằm ngủ trên giường (Cảnh 14)** hoặc **trao văn bản bằng hai tay (Cảnh 13)**, AI liên tục "mọc" lại chiếc tablet phát sáng, kính lúp đồng hoặc ba lô ngay trên giường ngủ và mâm cơm!
- **Khắc phục bắt buộc:** Tách bạch **Thẻ Nhân Vật Gốc (Base Character Ingredient — buông hai tay tự nhiên, KHÔNG cầm đạo cụ rời)** và **Thẻ Đạo Cụ Riêng (Prop Ingredient)**. Tận dụng đúng 3 ô Ingredients của Google Flow: `[Ô 1: Nhân vật sạch] + [Ô 2: Nhân vật 2 hoặc Đạo cụ chính] + [Ô 3: Bối cảnh chuẩn]`.

### 1.4. Khối mô tả neo (Anchor Block) trong Bible V1 thiếu 50% chi tiết trang phục & ngoại hình
- **Ví dụ điển hình:**
  - Tí Prompt chỉ khoá áo hoodie cam + ba lô xanh, **bỏ trống quần và giày** → AI tự bịa quần đùi, quần bò xanh, giày trắng, dép lê khác nhau ở mỗi cảnh toàn.
  - Ông Cả Bàn **bỏ quên chòm râu bạc và ria mép bạc** (trong ảnh có râu rõ rệt, trong chữ không nhắc một từ nào!), bỏ trống quần và dép → cảnh có râu, cảnh nhẵn nhụi.
  - Bà Hai trong chữ ghi "túi đồ nghề vải + sợi cáp nghe bệnh", nhưng trong ảnh tham chiếu hoàn toàn không có túi vải hay cáp; ngược lại trong ảnh có quần tím thêu gấu và guốc đen đính hoa đỏ thì chữ không ghi.
  - Anh Sáu và Giám Đốc có râu quai nón ngắn (light stubble) trong ảnh nhưng chữ không khoá.
- **Tài liệu đá nhau về Engine:** Bible V1 ghi dùng *"công cụ tích hợp của Muse, không phụ thuộc Flow/Veo"*, trong khi Kế hoạch V1 mục 6 ghi *"dựng bằng engine 2D theo lớp"*, mục 7 ghi *"2D minh hoạ thay 3D block"*. Toàn bộ quy chiếu cũ chưa được thiết kế cho **Google Flow + ElevenLabs**.

---

## PHẦN 2. LỖ HỔNG LOGIC THẾ GIỚI, TIMELINE MÙA 1 & KỊCH BẢN TẬP 1

### 2.1. Thảm hoạ mâu thuẫn Timeline 100 ngày trong Bảng 10 Tập Mùa 1
- **Lỗ hổng:**
  - Tập 01 mở ra vào **đầu kỳ nghỉ hè (tháng 6)** và Giám đốc ấn định hạn chót **đúng 100 ngày** (tức kết thúc vào giữa tháng 9 mùa thu — Ngày Giỗ Tổ Nghề).
  - Thế nhưng ngay **Tập 02** lại là **"Xin Chữ Đầu Năm" (Tết Nguyên Đán — tháng Giêng/tháng 2)**?! Nghỉ hè kiểu gì lại nhảy qua Tết Âm lịch, và 100 ngày tính kiểu gì từ tháng 6 sang tháng 2 năm sau?!
  - Chưa hết: **Tập 06** đã là **"Giỗ Tổ Nghề (giữa mùa)"**, rồi đến **Tập 10** lại tiếp tục **"Cả 3 tuyến dồn về Giỗ Tổ"**! Một chu kỳ 100 ngày lại có hai lễ Giỗ Tổ Nghề trùng tên!
- **Khắc phục trong V2:** Khoá trục thời gian thực tế **100 ngày liên tục từ Ngày 001 (Đầu tháng 6 — Tí nghỉ hè về làng) đến Ngày 100 (Rằm tháng Tám Âm lịch / Giữa tháng 9 — Đại lễ Giỗ Tổ Nghề)**. Đổi Tập 02 thành **"Lễ Khai Phím Mùa Hạ (Xin Chữ Nhập Môn)"** — giữ trọn nét duyên xin chữ `var`, `int`, `return` trên giấy điều đỏ cho lớp học trò hè mà khớp 100% logic thời gian! Đổi Tập 06 (Ngày thứ 50) thành **"Phiên Đo Kiểm Giữa Kỳ & Sự Cố Quá Nhiệt"**.

### 2.2. Lỗ hổng logic nghề nghiệp: "Gõ phím rào rào đều tăm tắp" & Sinh kế phi thực tế
- **Lỗ hổng:**
  1. Kịch bản V1 mô tả dân làng ngồi hiên nhà *"gõ phím đều tăm tắp, đứa nào gõ trật nhịp cả hiên bật cười"*. Khán giả mục tiêu là dân IT/Dev sẽ thấy cực kỳ ngô nghê: **lập trình là tư duy thuật toán, gỡ lỗi và kiểm thử, không phải gõ văn bản thuê theo nhịp trống!**
  2. Không giải thích được năm 2075 làng viết code cho ai, chạy ở đâu, sống bằng gì. Nếu chỉ chép code mực vào cuốn sổ giấy để cất tủ thì Tổng Đài việc gì phải bận tâm thu hồi, và đến Tập 09 khi mất mạng vùng, làm sao máy cổ 60 năm cứu được hạ tầng năm 2075?
  3. Chị Tư QA 45 tuổi mà tuyên bố *"Chị nếm code 30 năm rồi"* (15 tuổi đã làm QA trưởng?!) và dùng **kính lúp đồng soi chữ trên màn hình CRT** để tìm lỗi thiếu dấu ngoặc!
- **Khắc phục trong V2:**
  - Định nghĩa rõ: Làng Code Tay (lập năm 2015–2018 bởi nhóm kỹ sư hệ thống kỳ cựu khi làn sóng AI tự trị bắt đầu nuốt trọn ngành phần mềm) là **Khu Bảo Tồn Kỹ Nghệ Mã Thuần (Deterministic Bare-Metal Code)** duy nhất còn giữ giấy phép **Vùng Cách Ly Sóng (Air-Gapped RF Zone)**.
  - Sinh kế & giá trị thật của làng: Bảo trì các **vi mạch điều khiển tất định chạy độc lập không cần mạng (offline deterministic firmware)** cho hệ thống cống ngăn lũ đê sông Hồng, trạm bơm nông nghiệp, thiết bị y tế dự phòng tuyến xã và lưu trữ thuật toán gốc trên giấy kháng axit (**Sổ Dòng**).
  - Lý do thật sự khiến Tổng Đài quyết liệt thu hồi trong 100 ngày: Đề án **Đồng Bộ Lưới Hạ Tầng Quốc Gia 2075** muốn xoá bỏ trạm điều tiết đê điều độc lập cuối cùng này để đưa 100% lên đám mây Tổng Đài — mở đường cực kỳ logic cho cao trào Tập 09 khi bão từ/đứt cáp đám mây xảy ra và chỉ hệ thống mã cứng của làng cứu được tuyến đê!
  - Chị Tư QA (45 tuổi, **20 năm** làm kiểm định): Không soi màn hình tìm dấu phẩy bằng kính lúp một cách ngớ ngẩn; chị vận hành **Bàn Thử Tải Biên (Edge-Case Stress Rig)** — chuyên bơm dữ liệu khắc nghiệt ("nêm mắm muối quá tay") để bẫy chương trình sập nguồn, còn chiếc kính lúp đồng là vật bất ly thân để soi mối hàn vi mạch EPROM và bản in kim đối chiếu!

### 2.3. Lỗ hổng cơ chế mất sóng, xe tự hành và "ma thuật hoá" Cụ Tổ Server
- **Lỗ hổng 1 (Cổng làng):** Cảnh 1 Tí đứng *ngoài* cổng làng ở ngoại thành Hà Nội năm 2075 mà đã mất sạch sóng. **Sửa:** Ngoài cổng sóng Tổng Đài căng đét; chính khoảnh khắc Tí bước qua **Vòm Lưới Đồng Tiếp Địa (Faraday Arch)** của Cổng Làng thì sóng tụt về 0 ngay giữa câu nói của AI!
- **Lỗ hổng 2 (Xe Giám Đốc):** Cảnh 10 xe điện tự hành bóng loáng của Tổng Đài chạy tuốt vào đường gạch hẹp không sóng trong làng. **Sửa:** Xe tự hành dừng khựng đúng vạch đá xanh bên ngoài Vòm Lưới Đồng; Giám đốc Số Hoá bước bộ vào làng — vừa hợp lý kỹ thuật, vừa tạo khung hình điện ảnh đắt giá.
- **Lỗ hổng 3 (Cụ Tổ chớp đèn cuối Tập 1):** Kịch bản cũ cho Cụ Tổ tự dưng chớp đèn lúc nửa đêm *"như một trái tim già vừa nghe thấy tên mình trong bản án"* — vi phạm thẳng Luật số 5 của chính Bible (*"Không yếu tố siêu nhiên thật"*). **Sửa:** Buổi chiều Tí lén áp tablet vào hộp cáp nội bộ ở cột Anh Sáu gây nổ cầu chì số 7; tối đó khi Anh Sáu đóng lại mạch kiểm tra chẵn lẻ (parity check) toàn làng, xung kiểm tra đánh thức **bộ đếm Watchdog ngủ đông** ở Phân vùng 0 của Cụ Tổ, làm ổ cứng quay rít và đèn hổ phách nháy đúng mã nhị phân lỗi `SECTOR_00`! Không ma quỷ, 100% logic kỹ thuật mà vẫn lạnh sống lưng!

### 2.4. Lỗi lạm dụng Người Dẫn Chuyện (`DẪN`), lời thoại giảng đạo lý và lệch giọng vùng miền
- **Hiện trạng kịch bản V1:** Có hơn **55 đoạn `DẪN`** kể lể hộ cảm xúc nhân vật; cả 5 người lớn trong làng đều nói văn mẫu triết lý giống hệt nhau; mạch Cảnh 4–5–6–7 chỉ là đi dạo chào hỏi từng người không có xung đột nhân quả.
- **Lệch giọng Casting (`casting_locked.json`):** Giọng khoá của Tí (`Hao` — `M0rVwr32hdQ5UXpkI3ni`) là **giọng Nam Bộ**, trong khi cả làng và ông ngoại nói **giọng Bắc Bộ**, nhưng kịch bản lại viết Tí sống ở Hà Nội và nói từ ngữ miền Bắc (*"nhờ tý"*, *"đùa nhau à"*, *"chứ gì"*). Khi gen giọng ElevenLabs lên nghe cực kỳ giả tạo!
- **Khắc phục trong V2:**
  1. Thiết lập tiểu sử gia đình Tí sống tại **Siêu đô thị Nam Sài Gòn** (bố người Sài Gòn, mẹ là con gái Ông Cả Bàn rời làng vào Nam lập nghiệp). Mùa hè mẹ gửi Tí bay ra Bắc về quê ngoại ven sông Hồng! Khớp 100% với giọng miền Nam đã khoá của `Hao`, đồng thời tạo độ tương phản vùng miền – thế hệ cực kỳ tự nhiên trong lời thoại!
  2. Cắt giảm **70% lượng `DẪN` thừa**, chuyển sang hành động trực quan (**Show, Don't Tell**), và tách biệt hoàn toàn khẩu khí 6 nhân vật.
