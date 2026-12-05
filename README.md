# LÀNG NGHỀ CODE TAY — Studio Production Package (V3.0 Complete Season 1 Edition)

> **Hệ thống tài liệu sản xuất hoạt hình 3D Micro-Beveled Voxel trọn gói cấp Studio** — thiết kế chuyên biệt cho pipeline **Google Flow (Imagen + Veo + Scenebuilder)** kết hợp **ElevenLabs (`eleven_v3` / `eleven_multilingual_v2`)**.
> Phiên bản **V3.0** bao gồm: **Khoá nhân vật 360° (cả góc lưng qua vai OTS, chiều cao cm, bảng mã HEX, 11 nhân vật chính–phụ)**, **Cẩm nang đạo diễn chuyển cảnh mượt**, **32 Prompt tài sản gốc**, và **Trọn bộ 10 Tập Kịch Bản & Lời Thoại Director's Cut của cả Mùa 1**.

---

## 1. Tóm tắt Thế giới & Cốt truyện Mùa 1 (Logline)

**Năm 2075.** Trí tuệ nhân tạo trung tâm (**Tổng Đài**) vận hành 99,9% phần mềm và hạ tầng đô thị bằng khẩu lệnh tự nhiên. Giữa châu thổ sông Hồng, chỉ còn duy nhất một khu bảo tồn kỹ nghệ tự trị nằm sau **Vòm Lưới Đồng Cách Sóng (Faraday Arch)**: **Làng Code Tay** — nơi những nghệ nhân cuối cùng vẫn tự tay thiết kế và kiểm định các dòng **vi mã tất định (deterministic bare-metal firmware)** điều khiển bốn cửa cống ngăn lũ sông Hồng mà không phụ thuộc đám mây.

Đầu kỳ nghỉ hè, **Tí (Lê Minh Trí, 12 tuổi)** — cậu học trò Nam Sài Gòn nghiện ra lệnh cho AI vừa vô tình làm chập vòi cứu hoả phòng thi — bị mẹ gửi ra Bắc về quê ngoại sống cùng **Ông Cả Bàn (78 tuổi)**. Ngay khi Tí bắt đầu học gõ bốn dòng lệnh đầu đời trên chiếc bàn phím cơ mòn hết mặt chữ, **Giám đốc Số Hoá Trần Đức Khải** từ Tổng Đài về làng trao tối hậu thư **100 ngày** (từ đầu hạ `07/06` đến **Rằm Tháng Tám — Lễ Giỗ Tổ Nghề `15/09`**): quét 3D đưa toàn bộ làng vào bảo tàng mô phỏng vĩnh cửu và giải thể ngôi làng thật trước mùa mưa bão thu.

---

## 2. Kiến trúc Quy trình 6 Cổng Khoá & Chuyển Cảnh Mượt

```mermaid
flowchart TD
    G1["Cổng 1: Bible 360° & Hợp Đồng Liên Tục 10 Tập<br/>Khoá chiều cao cm, mã màu HEX, 11 vai chính-phụ & đồng hồ 100 ngày"] --> G2
    G2["Cổng 2: Thu Âm ElevenLabs Trước (Audio-First)<br/>Chuẩn hoá số Bắc/Nam + Gối âm J-Cut/L-Cut 1.5s -> Đo chính xác độ dài giây"] --> G3
    G3["Cổng 3: Thư Viện 32 Ingredients 16:9 Nền #E5DDD3<br/>Thẻ Mặt Trước (_FRONT) + Góc Lưng Qua Vai (_BACK_OTS) + Đạo cụ rời + Bối cảnh trống"] --> G4
    G4["Cổng 4: Sinh Video Google Flow theo Công Thức 6 Tầng<br/>Chia shot 5-7s + Khoá 3 chế độ Khẩu hình (A: Thoại / B: Cận tay & OTS / C: Đóng miệng)"] --> G5
    G5["Cổng 5: Scenebuilder Gọt Frame & Cầu Nối Chuyển Cảnh<br/>Gọt 8f đầu / 10f đuôi + Match-Cut / Foreground Wipe / Cut-on-Action + Mastering -14 LUFS"] --> G6
    G6["Cổng 6: Kiểm Định Chất Lượng 18 Điểm (Hard QA Gate)<br/>Xuất Master 16:9 + Phụ đề .SRT riêng"]
```

---

## 3. Những Đột Phá Của Bản V3.0 So Với Bản Nháp Gốc

| Trụ cột nâng cấp | Vấn đề ở bản sơ thảo ban đầu (V1) | Chuẩn khoá cứng ở bản Studio V3.0 |
|---|---|---|
| **Khoá Nhân Vật 360° & Dàn Vai Phụ** | Ảnh ngang dính dải mờ (blurred pillarbox); mắt Tí là 2 ô vuông phẳng lệch hẳn mắt tròn bóng của người lớn; đạo cụ dính cứng vào tay; quay góc sau lưng bị biến dạng gáy; quần chúng sinh ngẫu nhiên lộn xộn. | Đồng bộ chuẩn **Micro-Beveled Voxel**; cung cấp **32 Prompt Ingredients sạch nền `#E5DDD3`** gồm cả thẻ Mặt Trước (`_FRONT`) và Góc Lưng Qua Vai (`_BACK_OTS`), khoá cứng chiều cao từ `142cm` (Tí) đến `175cm` (Anh Sáu), bảng mã HEX và khoá thêm **4 Nhân vật Phụ Xuyên Suốt** (Kỹ sư Minh, Thợ trẻ Nam, Bác Mão, Vlogger Khoa). |
| **Kỹ Thuật Chuyển Cảnh Mượt** | Hết cảnh cắt phụp sang cảnh mới như ghép slide, nhân vật khựng 0.5s đầu clip. | Thiết kế cầu nối **`[CHUYỂN CẢNH MƯỢT]`** tại 100% ranh giới cảnh xuyên suốt 10 tập phim (`Visual Match-Cut`, `Cut-on-Action`, `Foreground Wipe`, `Whip-Pan`, `Save-Frame Chaining` và `J-Cut/L-Cut`), kèm quy tắc gọt 8 frame đầu / 10 frame cuối trong Scenebuilder. |
| **Cốt Truyện 100 Ngày Không Lỗ Hổng** | Đang nghỉ hè Tập 1 lại nhảy sang Tết Nguyên Đán ở Tập 2, hai lễ Giỗ Tổ trùng nhau ở Tập 6 và Tập 10, dân làng ngồi gõ phím đồng diễn phi lý, Cụ Tổ tự chớp đèn kiểu tâm linh. | Trục **100 ngày liên tục (`07/06 → 15/09/2075`)** khớp lịch học và mùa bão sông Hồng; nghề làng là bảo trì **firmware cống ngăn lũ chạy độc lập**; toàn bộ 3 mảnh **Dòng Đầu Tiên** được khôi phục bằng kỹ thuật phần cứng và đối khớp chữ ký băm hiến pháp lõi năm 2016. |
| **Lời Thoại & Mảng Miếng Hài (Running Gags)** | Hơn 55 đoạn `DẪN` giảng giải đạo lý; nhân vật nói văn mẫu giống nhau; Tí ở Hà Nội nhưng dùng giọng miền Nam (`Hao`). | Xây dựng 7 mảng miếng hài tình huống xuyên suốt (phản xạ gọi *"Tổng Đài ơi"* giảm dần từ 4 về 0 của Tí, kẻng đĩa cứng Mainframe của Bác Mão, chuông xe đạp bất đồng bộ của Anh Sáu, cái đẩy kính 2mm của Chị Tư...); khớp hoàn hảo phương ngữ Nam Sài Gòn – Bắc Bộ; tiết chế `DẪN` tối đa. |

---

## 4. Bản Đồ Kho Tài Liệu Đầy Đủ

### `00 - Quy Trình & Đạo Diễn Hình Ảnh/`
- [`00-bao-cao-kiem-toan-va-nang-cap-v3.md`](./00%20-%20Quy%20Tr%C3%ACnh%20%26%20%C4%90%E1%BA%A1o%20Di%E1%BB%85n%20H%C3%ACnh%20%E1%BA%A2nh/00-bao-cao-kiem-toan-va-nang-cap-v3.md) — Báo cáo đối chiếu toàn bộ lỗi V1 và hệ thống khắc phục V3.
- [`01-quy-trinh-san-xuat-google-flow-elevenlabs-v3.md`](./00%20-%20Quy%20Tr%C3%ACnh%20%26%20%C4%90%E1%BA%A1o%20Di%E1%BB%85n%20H%C3%ACnh%20%E1%BA%A2nh/01-quy-trinh-san-xuat-google-flow-elevenlabs-v3.md) — Quy trình vận hành chuẩn 6 cổng khoá (Audio-First, Ingredients 3 ô, 3 chế độ khẩu hình, QA 18 điểm).
- [`02-nghe-thuat-chuyen-canh-muot-va-continuity-flow.md`](./00%20-%20Quy%20Tr%C3%ACnh%20%26%20%C4%90%E1%BA%A1o%20Di%E1%BB%85n%20H%C3%ACnh%20%E1%BA%A2nh/02-nghe-thuat-chuyen-canh-muot-va-continuity-flow.md) — Cẩm nang 7 kỹ thuật chuyển cảnh điện ảnh mượt mà trên Google Flow Scenebuilder, quy tắc 30°/180° và tầm mắt trẻ em – người lớn.

### `01 - Bible Khoá Nhân Vật 360 & Thế Giới/`
- [`bible-v3-khoa-nhan-vat-va-the-gioi.md`](./01%20-%20Bible%20Kho%C3%A1%20Nh%C3%A2n%20V%E1%BA%ADt%20360%20%26%20Th%E1%BA%BF%20Gi%E1%BB%9Bi/bible-v3-khoa-nhan-vat-va-the-gioi.md) — Hồ sơ khoá cứng 360° của 7 nhân vật chính + 4 nhân vật phụ cố định, thước đo chiều cao cm, bảng mã HEX và toàn văn 3 mảnh *Dòng Đầu Tiên*.
- [`bo-prompt-32-ingredients-goc-360-flow.md`](./01%20-%20Bible%20Kho%C3%A1%20Nh%C3%A2n%20V%E1%BA%ADt%20360%20%26%20Th%E1%BA%BF%20Gi%E1%BB%9Bi/bo-prompt-32-ingredients-goc-360-flow.md) — Trọn bộ **32 Prompt tiếng Anh** sinh thẻ nhân vật mặt trước, góc lưng OTS, nhân vật phụ, đạo cụ và 8 bối cảnh trống nền `#E5DDD3`.
- [`ke-hoach-cot-truyen-va-hop-dong-lien-tuc-10-tap.md`](./01%20-%20Bible%20Kho%C3%A1%20Nh%C3%A2n%20V%E1%BA%ADt%20360%20%26%20Th%E1%BA%BF%20Gi%E1%BB%9Bi/ke-hoach-cot-truyen-va-hop-dong-lien-tuc-10-tap.md) — Ma trận 7 mảng miếng hài xuyên suốt và Hợp đồng Bàn giao Liên tục (`Input → Output`) của cả 10 tập phim.

### `02 - Kịch Bản & Lời Thoại Trọn Bộ Mùa 1 (10 Tập)/`
1. [`ep01-vung-trang-song-cuoi-cung.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i%20Tr%E1%BB%8Dn%20B%E1%BB%99%20M%C3%B9a%201%20%2810%20T%E1%BA%ADp%29/ep01-vung-trang-song-cuoi-cung.md) — **Tập 01: Vùng Trắng Sóng Cuối Cùng** *(Ngày 001–002 | Còn 100 → 99 ngày)*
2. [`ep02-le-khai-phim-mua-ha.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i%20Tr%E1%BB%8Dn%20B%E1%BB%99%20M%C3%B9a%201%20%2810%20T%E1%BA%ADp%29/ep02-le-khai-phim-mua-ha.md) — **Tập 02: Lễ Khai Phím Mùa Hạ** *(Ngày 003–005 | Còn 98 → 96 ngày)*
3. [`ep03-lop-hoc-khong-phim-xoa.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i%20Tr%E1%BB%8Dn%20B%E1%BB%99%20M%C3%B9a%201%20%2810%20T%E1%BA%ADp%29/ep03-lop-hoc-khong-phim-xoa.md) — **Tập 03: Lớp Học Không Phím Xoá** *(Ngày 012–015 | Còn 89 → 86 ngày)*
4. [`ep04-nha-kho-ban-phim-co.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i%20Tr%E1%BB%8Dn%20B%E1%BB%99%20M%C3%B9a%201%20%2810%20T%E1%BA%ADp%29/ep04-nha-kho-ban-phim-co.md) — **Tập 04: Nhà Kho Bàn Phím Cổ** *(Ngày 027–029 | Còn 74 → 72 ngày)*
5. [`ep05-ba-hai-bat-mach-xa-ben.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i%20Tr%E1%BB%8Dn%20B%E1%BB%99%20M%C3%B9a%201%20%2810%20T%E1%BA%ADp%29/ep05-ba-hai-bat-mach-xa-ben.md) — **Tập 05: Bà Hai Bắt Mạch Xã Bên** *(Ngày 039–041 | Còn 62 → 60 ngày)*
6. [`ep06-phien-do-kiem-giua-ky.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i%20Tr%E1%BB%8Dn%20B%E1%BB%99%20M%C3%B9a%201%20%2810%20T%E1%BA%ADp%29/ep06-phien-do-kiem-giua-ky.md) — **Tập 06: Phiên Đo Kiểm Giữa Kỳ** *(Ngày 050–052 | Còn 51 → 49 ngày)*
7. [`ep07-hoi-dau-tay-nghe-ven-de.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i%20Tr%E1%BB%8Dn%20B%E1%BB%99%20M%C3%B9a%201%20%2810%20T%E1%BA%ADp%29/ep07-hoi-dau-tay-nghe-ven-de.md) — **Tập 07: Hội Đấu Tay Nghề Ven Đê** *(Ngày 066–068 | Còn 35 → 33 ngày)*
8. [`ep08-ong-kinh-cua-ke-la.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i%20Tr%E1%BB%8Dn%20B%E1%BB%99%20M%C3%B9a%201%20%2810%20T%E1%BA%ADp%29/ep08-ong-kinh-cua-ke-la.md) — **Tập 08: Ống Kính Của Kẻ Lạ** *(Ngày 079–081 | Còn 22 → 20 ngày)*
9. [`ep09-ba-ngay-troi-cam-mang-tat.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i%20Tr%E1%BB%8Dn%20B%E1%BB%99%20M%C3%B9a%201%20%2810%20T%E1%BA%ADp%29/ep09-ba-ngay-troi-cam-mang-tat.md) — **Tập 09: Ba Ngày Trời Câm Mạng Tắt** *(Ngày 096–099 | Còn 4 → 1 ngày)*
10. [`ep10-dong-code-dau-tien-dong-code-cuoi-cung.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i%20Tr%E1%BB%8Dn%20B%E1%BB%99%20M%C3%B9a%201%20%2810%20T%E1%BA%ADp%29/ep10-dong-code-dau-tien-dong-code-cuoi-cung.md) — **Tập 10: Dòng Code Đầu Tiên, Dòng Code Cuối Cùng** *(Ngày 100 — Đại Lễ Giỗ Tổ Nghề)*

### `03 - Phân Cảnh & Prompt Chuyển Mượt Google Flow/`
- [`ep01-master-shotlist-75-shots-flow.md`](./03%20-%20Ph%C3%A2n%20C%E1%BA%A3nh%20%26%20Prompt%20Chuy%E1%BB%83n%20M%C6%B0%E1%BB%A3t%20Google%20Flow/ep01-master-shotlist-75-shots-flow.md) — Bảng phân cảnh nối mượt toàn bộ 15 cảnh Tập 01 (tích hợp thẻ `_BACK_OTS`, Match-Cut, Wipe, Frame-Chain).
- [`bo-prompt-chuyen-canh-dac-sac-ep02-den-ep10.md`](./03%20-%20Ph%C3%A2n%20C%E1%BA%A3nh%20%26%20Prompt%20Chuy%E1%BB%83n%20M%C6%B0%E1%BB%A3t%20Google%20Flow/bo-prompt-chuyen-canh-dac-sac-ep02-den-ep10.md) — Tuyển tập 27 đại cảnh và cầu nối chuyển cảnh đặc sắc nhất từ Tập 02 đến Tập 10.

### `04 - Âm Thanh & Kịch Bản Thu Âm ElevenLabs/`
- [`casting_locked_v3.json`](./04%20-%20%C3%82m%20Thanh%20%26%20K%E1%BB%8Bch%20B%E1%BA%A3n%20Thu%20%C3%82m%20ElevenLabs/casting_locked_v3.json) — Cấu hình khoá giọng 7 vai chính + thiết kế giọng 4 vai phụ cố định + chuẩn gối âm J-Cut/L-Cut và `-14 LUFS`.
- [`ep01-elevenlabs-tts-script-full.md`](./04%20-%20%C3%82m%20Thanh%20%26%20K%E1%BB%8Bch%20B%E1%BA%A3n%20Thu%20%C3%82m%20ElevenLabs/ep01-elevenlabs-tts-script-full.md) — Bản thu âm chuẩn hoá phiên âm tiếng Việt hoàn chỉnh cho Tập 01 Director's Cut.

### `05 - Tư Liệu Gốc Đối Chiếu (V1 Audit)/`
- Lưu trữ 7 ảnh tham chiếu V1 ban đầu phục vụ đối chiếu lỗi viền mờ và lệch giải phẫu voxel.
