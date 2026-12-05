# LÀNG NGHỀ CODE TAY — Studio Production Package (V2.0 Hard-Locked)

> **Bộ tài liệu chuẩn hoá toàn diện cho Seri Hoạt Hình 3D Micro-Beveled Voxel "Làng Nghề Code Tay"** — thiết kế chuyên biệt cho pipeline sản xuất **Google Flow (Imagen + Veo + Scenebuilder)** kết hợp **ElevenLabs (`eleven_v3` / `eleven_multilingual_v2`)**.

---

## 1. Giới thiệu Dự án (Logline)

**Năm 2075.** Trí tuệ nhân tạo trung tâm (**Tổng Đài**) vận hành 99,9% phần mềm và hạ tầng đô thị bằng giọng nói tự nhiên. Giữa châu thổ sông Hồng, chỉ còn duy nhất một khu bảo tồn kỹ nghệ tự trị nằm sau **Vòm Lưới Đồng Cách Sóng**: **Làng Code Tay** — nơi những nghệ nhân cuối cùng vẫn tự tay viết và kiểm định các dòng **vi mã tất định (deterministic bare-metal firmware)** điều khiển hệ thống cống ngăn lũ sông Hồng mà không phụ thuộc đám mây.

Mùa hè năm ấy, **Tí (Lê Minh Trí, 12 tuổi)** — một cậu nhóc Nam Sài Gòn nghiện ra lệnh cho AI vừa làm chập phòng thi ở trường — bị mẹ gửi ra Bắc về quê ngoại sống cùng **Ông Cả Bàn (78 tuổi)**. Đúng lúc Tí bắt đầu học gõ bốn dòng lệnh đầu đời trên chiếc bàn phím cơ mòn hết mặt chữ, **Giám đốc Số Hoá** từ Tổng Đài về làng trao tối hậu thư **100 ngày**: quét 3D đưa cả làng vào bảo tàng mô phỏng và giải thể ngôi làng thật trước ngày **Rằm Tháng Tám — Đại Lễ Giỗ Tổ Nghề**.

---

## 2. Kiến trúc Quy trình Sản xuất 6 Cổng Khoá (Google Flow + ElevenLabs)

```mermaid
flowchart TD
    G1["Cổng 1: Bible V2 & Sổ Cái Liên Tục<br/>Khoá logic kỹ thuật, trạng thái đạo cụ & timeline 100 ngày"] --> G2
    G2["Cổng 2: Thu Âm ElevenLabs Trước (Audio-First)<br/>Chuẩn hoá số Bắc/Nam + Thông số riêng từng vai -> Đo chính xác độ dài giây"] --> G3
    G3["Cổng 3: Thư Viện 21 Ingredients Sạch (16:9 #E5DDD3)<br/>Tách rời Nhân vật tay không / Đạo cụ rời / Bối cảnh trống"] --> G4
    G4["Cổng 4: Sinh Video Google Flow theo Công thức 6 Tầng<br/>Chia shot 5-7s khớp file thoại + Khoá 3 chế độ Khẩu hình A/B/C"] --> G5
    G5["Cổng 5: Scenebuilder & Hậu kỳ NLE/DAW<br/>Nối First/Last Frame + Trục 180 độ + Lồng Room-Tone & Mastering -14 LUFS"] --> G6
    G6["Cổng 6: Kiểm Định Chất Lượng 15 Điểm (Hard QA Gate)<br/>Xuất Master 16:9 + Phụ đề .SRT riêng"]
```

---

## 3. Tóm tắt Nâng cấp Cốt lõi từ Bản Nháp V1 sang Bản Khoá Cứng V2

| Hạng mục | Lỗ hổng ở bộ tài liệu cũ (V1) | Giải pháp khoá cứng ở hệ thống mới (V2) |
|---|---|---|
| **Đồng nhất Nhân vật 3D** | Ảnh ngang ghép viền mờ (blurred pillarbox) gây loạn Veo; mắt Tí là 2 chấm pixel vuông trong khi người lớn là mắt tròn bóng kiểu Pixar; đạo cụ (tablet, kính lúp, ba lô) dán cứng vào tay/lưng nhân vật; thiếu mô tả quần, giày và râu bạc của Ông Cả. | Khoá chuẩn giải phẫu **Micro-Beveled Voxel** duy nhất toàn seri; tách 21 thẻ Ingredients nền phẳng `#E5DDD3` không cầm đạo cụ; khoá cứng trang phục đầu–chân trong mọi shot prompt. |
| **Timeline Mùa 1 (10 Tập)** | Tập 1 nghỉ hè đếm ngược 100 ngày, nhưng Tập 2 lại nhảy sang Tết Nguyên Đán ("Xin Chữ Đầu Năm"), Tập 6 và Tập 10 trùng lặp hai lễ Giỗ Tổ Nghề. | Khoá trục **100 ngày liên tục** từ đầu hè (`07/06/2075`) đến **Rằm Tháng Tám Giỗ Tổ Nghề (`15/09/2075`)**; đổi Tập 2 thành *Lễ Khai Phím Mùa Hạ*, Tập 6 thành *Phiên Đo Kiểm Giữa Kỳ*. |
| **Logic Nghề IT & Thế giới** | Dân làng ngồi gõ phím "rào rào đều tăm tắp" như máy khâu; không rõ sinh kế; Chị Tư 45 tuổi lại có "30 năm kinh nghiệm" soi lỗi code trên màn hình bằng kính lúp; Cụ Tổ tự chớp đèn lúc nửa đêm không rõ nguyên nhân vật lý. | Làng vận hành **firmware cống ngăn lũ đê sông Hồng** và thiết bị dự phòng mất mạng; Chị Tư (20 năm nghề) dùng **Hộp Thử Tải Biên** bẫy sập app AI của Tí; sự cố Tí làm nổ **Cầu chì số 7** kích hoạt xung kiểm tra đánh thức bộ đếm Watchdog ở `SECTOR_00` của Cụ Tổ (100% logic điện tử). |
| **Lời thoại & Giọng đọc** | Hơn 55 đoạn `DẪN` giảng giải hộ cảm xúc; các nhân vật nói chung một giọng triết lý; Tí ở Hà Nội nhưng lại khoá giọng miền Nam (`Hao`). | Thiết lập Tí sống ở **Nam Sài Gòn** bay ra Bắc về quê ngoại (khớp 100% giọng `Hao` và đối lập thú vị với phương ngữ Bắc Bộ của làng); viết mới toàn bộ lời thoại Tập 01 sắc gọn, giàu hành động, giảm >75% `DẪN`. |

---

## 4. Cấu trúc Thư mục Dự án

### `00 - Quy Trình & Chuẩn Sản Xuất/`
- [`00-audit-lo-hong-va-huong-khac-phuc.md`](./00%20-%20Quy%20Tr%C3%ACnh%20%26%20Chu%E1%BA%A9n%20S%E1%BA%A3n%20Xu%E1%BA%A5t/00-audit-lo-hong-va-huong-khac-phuc.md) — Báo cáo kiểm toán chi tiết toàn bộ lỗi hình ảnh, kịch bản, timeline và âm thanh của bản V1.
- [`01-quy-trinh-san-xuat-google-flow-elevenlabs.md`](./00%20-%20Quy%20Tr%C3%ACnh%20%26%20Chu%E1%BA%A9n%20S%E1%BA%A3n%20Xu%E1%BA%A5t/01-quy-trinh-san-xuat-google-flow-elevenlabs.md) — Quy trình vận hành chuẩn (SOP) 6 giai đoạn từ tiền kỳ, thu âm Audio-First, cấu trúc prompt 6 tầng trên Google Flow, nối cảnh Scenebuilder đến bảng QA 15 điểm.

### `01 - Bible & Hồ Sơ Khoá Nhân Vật/`
- [`bible-v2-lang-nghe-code-tay.md`](./01%20-%20Bible%20%26%20H%E1%BB%93%20S%C6%A1%20Kho%C3%A1%20Nh%C3%A2n%20V%E1%BA%ADt/bible-v2-lang-nghe-code-tay.md) — Hiến pháp thẩm mỹ Voxel, 10 Luật Thế giới V2, Hồ sơ khoá cứng 7 Nhân vật + 6 Đạo cụ + 7 Bối cảnh và DNA ngôn ngữ riêng từng vai.
- [`bo-prompt-sinh-ingredients-goc-flow.md`](./01%20-%20Bible%20%26%20H%E1%BB%93%20S%C6%A1%20Kho%C3%A1%20Nh%C3%A2n%20V%E1%BA%ADt/bo-prompt-sinh-ingredients-goc-flow.md) — Trọn bộ **21 Prompt tiếng Anh hoàn chỉnh** để sinh lại toàn bộ thẻ Ingredients nhân vật (tay không, nền `#E5DDD3`), đạo cụ và bối cảnh trống trên Google Flow / Imagen.
- [`ke-hoach-mua-1-10-tap-v2.md`](./01%20-%20Bible%20%26%20H%E1%BB%93%20S%C6%A1%20Kho%C3%A1%20Nh%C3%A2n%20V%E1%BA%ADt/ke-hoach-mua-1-10-tap-v2.md) — Đề cương chi tiết 10 tập Mùa 1 theo đồng hồ đếm ngược 100 ngày, khoá chặt nhân quả 3 tuyến A – B – C.

### `02 - Kịch Bản & Lời Thoại/`
- [`ep01-kich-ban-va-loi-thoai-v3-full.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i/ep01-kich-ban-va-loi-thoai-v3-full.md) — Kịch bản và lời thoại Tập 01 (*"Vùng Trắng Sóng Cuối Cùng"*) viết lại mới 100% qua 15 cảnh liên hoàn, kèm Sổ Cái Liên Tục khoá sang Tập 02.
- [`ep01-google-flow-shotlist-prompts.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i/ep01-google-flow-shotlist-prompts.md) — Bảng phân cảnh thực chiến cho Google Flow: chỉ định rõ 3 ô Ingredients, chế độ khẩu hình (`Mode A/B/C`), kỹ thuật nối Frame và khối Prompt tiếng Anh copy-paste trực tiếp.

### `03 - Âm Thanh ElevenLabs/`
- [`casting_locked_v2.json`](./03%20-%20%C3%82m%20Thanh%20ElevenLabs/casting_locked_v2.json) — File cấu hình khoá 7 `voice_id` kèm thông số diễn xuất chuẩn (`stability`, `similarity_boost`, `style`, `speed`), câu mẫu kiểm tra đầu ca và chuẩn hậu kỳ `-14 LUFS`.
- [`ep01-elevenlabs-tts-pack.md`](./03%20-%20%C3%82m%20Thanh%20ElevenLabs/ep01-elevenlabs-tts-pack.md) — Gói toàn bộ câu thoại Tập 01 đã chuẩn hoá chữ số theo phương ngữ Bắc/Nam, phiên âm thuật ngữ tiếng Việt mượt và gắn sẵn thẻ diễn xuất cho `eleven_v3`.

### `04 - Tư Liệu Gốc Đối Chiếu (V1 Audit)/`
- Lưu trữ bộ ảnh tham chiếu V1 ban đầu để đối chiếu trực quan các lỗi viền mờ pillarbox, lệch chuẩn mắt voxel và đạo cụ dính tay đã phân tích trong báo cáo kiểm toán.

---

## 5. Thứ tự Triển khai Sản xuất Ngay (Quick Start)

1. **Bước 1 (Tạo thư viện gốc trên Google Flow):** Mở [`bo-prompt-sinh-ingredients-goc-flow.md`](./01%20-%20Bible%20%26%20H%E1%BB%93%20S%C6%A1%20Kho%C3%A1%20Nh%C3%A2n%20V%E1%BA%ADt/bo-prompt-sinh-ingredients-goc-flow.md), sinh đủ 21 ảnh `16:9` nền phẳng `#E5DDD3` và lưu vào thư mục Asset của dự án trên Flow.
2. **Bước 2 (Sinh trục âm thanh trước — Audio-First):** Mở [`casting_locked_v2.json`](./03%20-%20%C3%82m%20Thanh%20ElevenLabs/casting_locked_v2.json) và [`ep01-elevenlabs-tts-pack.md`](./03%20-%20%C3%82m%20Thanh%20ElevenLabs/ep01-elevenlabs-tts-pack.md) để sinh toàn bộ file thoại Tập 01 trên ElevenLabs, xếp lên timeline phần mềm dựng để chốt độ dài chính xác từng câu.
3. **Bước 3 (Sinh video phân cảnh trên Google Flow):** Chạy lần lượt các khối lệnh trong [`ep01-google-flow-shotlist-prompts.md`](./02%20-%20K%E1%BB%8Bch%20B%E1%BA%A3n%20%26%20L%E1%BB%9Di%20Tho%E1%BA%A1i/ep01-google-flow-shotlist-prompts.md) kèm đúng 3 ô Ingredients chỉ định; nối cảnh trong **Scenebuilder**.
4. **Bước 4 (Hậu kỳ & Duyệt cổng cuối):** Đối chiếu đủ 15 tiêu chí trong [`01-quy-trinh-san-xuat-google-flow-elevenlabs.md`](./00%20-%20Quy%20Tr%C3%ACnh%20%26%20Chu%E1%BA%A9n%20S%E1%BA%A3n%20Xu%E1%BA%A5t/01-quy-trinh-san-xuat-google-flow-elevenlabs.md) trước khi xuất bản Master.
