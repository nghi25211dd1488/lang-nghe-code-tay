# BÁO CÁO KIỂM TOÁN LỖ HỔNG & TỔNG QUAN NÂNG CẤP TOÀN DIỆN (V1 → V3.0 STUDIO EDITION)

Tài liệu này ghi nhận toàn bộ kết quả kiểm toán từ bộ hồ sơ nháp V1 trên Google Drive và hệ thống giải pháp triệt để đã triển khai trong phiên bản **V3.0 Studio Edition**.

---

## 1. Xử lý Triệt để Lỗi Không Đồng Nhất Nhân Vật & Hình Ảnh 3D

| Hạng mục lỗi ở Bản V1 | Nguyên nhân kỹ thuật gây hỏng video trên Google Flow | Giải pháp Khoá Cứng trong Bản V3.0 |
|---|---|---|
| **Viền mờ phóng đại (Blurred Pillarbox)** | 4/7 ảnh ngang (`ong-ca-ban`, `ba-hai`, `ti-prompt`, `tu-qa`) ghép ảnh dọc 9:16 đè lên hai dải mờ hai bên khiến Veo nhận diện nhầm là vật cản tiền cảnh nhoè và làm sai màu ánh sáng toàn cảnh. | Toàn bộ **32 Thẻ Ingredients V3** đặt trên nền phẳng đơn sắc `#E5DDD3` chuẩn 16:9 gốc, cấm tuyệt đối viền mờ hai bên. |
| **Lệch chuẩn mắt & hạt Voxel giữa các nhân vật** | Tí Prompt dùng mắt 2 ô pixel vuông phẳng kiểu đồ chơi khối thô, trong khi Ông Cả, Chị Tư, Anh Sáu, Giám Đốc lại dùng nhãn cầu tròn bóng kiểu Pixar và vẽ râu/hoa văn 2D đè lên khối vuông. | Khoá cứng chuẩn **Unified Micro-Beveled Voxel** duy nhất toàn seri: đồng bộ kích thước hạt voxel, chất liệu nhựa mờ PBT và mắt khối bo góc nâu ấm cho cả 11 nhân vật. |
| **Đạo cụ dán cứng vào tay/lưng nhân vật** | Ảnh gốc của Tí dán chặt tablet sáng xanh + ba lô; Chị Tư dán chặt kính lúp; Giám Đốc kẹp chặt tablet đen khiến cảnh ăn cơm, ngủ đêm, trao văn bản bằng hai tay đều bị lỗi mọc đạo cụ. | Tách bạch hoàn toàn **Thẻ Nhân Vật Tay Không (`CHAR_*`)** và **Thẻ Đạo Cụ Rời (`PROP_*`)** để phối hợp linh hoạt vào 3 ô Ingredients của Google Flow. |
| **Trôi hình khi quay Góc Qua Vai (Over-The-Shoulder)** | Chỉ có ảnh mặt trước nên khi quay từ sau lưng nhân vật A nhìn sang nhân vật B, AI tự bịa kiểu tóc sau gáy hoặc thêu rồng phượng lạ lên lưng áo Ông Cả. | Bổ sung trọn bộ **Thẻ Góc Lưng Qua Vai (`_BACK_OTS`)** cho toàn bộ dàn nhân vật chính và khoá cứng chiều cao từng cm + mã màu HEX riêng biệt. |
| **Quần chúng ngẫu nhiên phá vỡ phong cách** | Các cảnh đường làng, họp đình, vlogger xuất hiện người lạ không có thẻ khoá khiến mỗi cảnh một kiểu trang phục lộn xộn. | Khoá thêm **4 Nhân vật Phụ Xuyên Suốt (`CHAR_08` đến `CHAR_11`)**: Kỹ sư Minh (mẹ Tí), Thợ trẻ Nam, Bác Mão gác cổng và Vlogger Khoa. |

---

## 2. Xử lý Triệt để Lỗ Hổng Logic Thế Giới, Timeline & Kịch Bản

1. **Khắc phục thảm hoạ đứt gãy Timeline 100 ngày:**
   - Bản V1 để Tập 1 mở ra vào mùa hè đếm ngược 100 ngày tới Giỗ Tổ, nhưng sang Tập 2 lại ăn Tết Nguyên Đán (*Xin Chữ Đầu Năm*) và Tập 6 đã cúng *Giỗ Tổ Nghề* trùng với Tập 10.
   - Bản V3 khoá cứng trục **100 ngày liên tục từ Đầu Hạ (`07/06/2075`) đến Rằm Tháng Tám Giỗ Tổ Nghề (`15/09/2075`)**, khớp 100% lịch nghỉ hè của học sinh Việt Nam và mùa mưa bão sông Hồng thật sự vào tháng 8–9.
2. **Đặt nền tảng Kỹ thuật & Sinh kế hợp lý 100% cho khán giả IT/Dev:**
   - Xoá bỏ cảnh "gõ phím rào rào đều tăm tắp như máy khâu" và cảnh Chị Tư 45 tuổi mà "có 30 năm kinh nghiệm dùng kính lúp soi lỗi thiếu dấu ngoặc trên màn hình".
   - Định vị rõ Làng Code Tay bảo trì **vi mã tất định chạy độc lập (bare-metal deterministic firmware)** cho hệ thống cống ngăn lũ đê sông Hồng sau **Vòm Lưới Đồng Cách Sóng (Faraday Arch)** — giải thích trọn vẹn vì sao qua cổng là mất sóng tức thì, vì sao xe tự hành phải dừng ngoài cổng, vì sao Tổng Đài muốn thu hồi lưới đê và vì sao đêm bão mất mạng ở Tập 09 chỉ có làng cứu được vùng bãi bồi!
3. **Nâng cấp Nghệ thuật Chuyển cảnh Mượt & Trọn bộ 10 Tập Kịch bản Lời thoại:**
   - Mọi ranh giới chuyển cảnh xuyên suốt cả 10 tập phim đều được thiết kế sẵn cầu nối thị giác và âm thanh (`Visual Match-Cut`, `Cut-on-Action`, `Foreground Wipe`, `J-Cut / L-Cut`, `Frame-Chaining`).
   - Khớp hoàn hảo phương ngữ Nam Sài Gòn của Tí (`Hao`) với phương ngữ Bắc Bộ làng nghề của ông ngoại và dân làng; lồng ghép 7 mảng miếng hài xuyên suốt (`Running Gags`) tự nhiên, cuốn hút, không rao giảng đạo lý khô cứng.
