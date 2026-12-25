# Kế hoạch nội dung — Metro Thế Giới

File này điều phối agent tự động viết bài hàng ngày (xem `.claude` routine "Daily metro article"). **Agent hàng ngày phải đọc file này trước, chọn 1 mục đầu tiên còn `[ ]` trong bảng bên dưới, viết bài, rồi đánh dấu `[x]` và điền tên file.**

## Quy tắc chọn đề tài

- Đi từ trên xuống, chọn mục `[ ]` đầu tiên chưa làm.
- Nếu đã hết mục trong bảng (tất cả đều `[x]`), tự thêm 10-15 dòng mới vào cuối bảng theo cùng cấu trúc (đầu việc dự án metro × một quốc gia có hệ thống metro/MRT/subway thật, chưa dùng), ưu tiên các đầu việc/quốc gia chưa từng xuất hiện trong bảng.
- Không lặp lại đúng cặp (đầu việc, quốc gia) đã có trong bảng.
- Nội dung phải mang tính tổng hợp kiến thức kỹ thuật phổ biến, không bịa số liệu/sự kiện cụ thể của một dự án thật mà không chắc chắn — xem "Quy tắc nội dung" trong file routine prompt.

## Đã xuất bản

- [x] TBM (khiên đào hầm) — Nhật Bản — `tbm-nhat-ban`
- [x] Thi công ga ngầm (tường vây, top-down) — Singapore — `ga-ngam-singapore`
- [x] Đào hở Cut & Cover — Đức — `cut-cover-duc`
- [x] Nghiên cứu tiền khả thi & quy hoạch mạng lưới metro — Pháp (Paris) — `quy-hoach-metro-phap`
- [x] Thiết kế cơ sở & thiết kế kỹ thuật tuyến metro — Hàn Quốc (Seoul) — `thiet-ke-metro-han-quoc`
- [x] Đấu thầu quốc tế & lựa chọn nhà thầu EPC — Vương quốc Anh (London Crossrail/Elizabeth Line) — `dau-thau-metro-anh`
- [x] Giải phóng mặt bằng & di dời hạ tầng ngầm hiện hữu — Hà Lan (Amsterdam) — `giai-phong-mat-bang-ha-lan`
- [x] Khảo sát địa chất & đánh giá rủi ro trước thi công — Trung Quốc (Thượng Hải) — `khao-sat-dia-chat-thuong-hai`
- [x] Phương pháp NATM (đào hầm kiểu Áo mới) — Áo (Vienna) — `natm-ao`
- [x] Đường hầm dìm (Immersed tube tunnel) — vượt sông/biển — Hồng Kông — `duong-ham-dim-hong-kong`
- [x] Thi công ga metro nhiều tầng, kết nối trung tâm thương mại — Trung Quốc (Thâm Quyến) — `ga-da-tang-tham-quyen`
- [x] Kiểm soát lún và bảo vệ công trình di sản khi thi công ngầm — Ý (Rome) — `bao-ve-di-san-rome`
- [x] Thi công metro trên cao (elevated/viaduct) — Thái Lan (Bangkok) — `metro-tren-cao-bangkok`
- [x] Hệ thống PCCC & thoát hiểm khẩn cấp trong ga ngầm — Singapore — `pccc-ga-ngam-singapore`
- [x] Sản xuất & vận chuyển đoàn tàu (rolling stock) — Đức (Siemens) — `doan-tau-duc`
- [x] Mô hình hợp tác công-tư (PPP) trong tài trợ dự án metro — Brazil (São Paulo) — `ppp-tai-tro-sao-paulo`
- [x] Thiết kế hầm metro vượt đứt gãy địa chất hoạt động (active fault crossing) — Thổ Nhĩ Kỳ (Izmir) — `vuot-dut-gay-izmir`

## Hàng chờ — Giai đoạn khởi tạo & chuẩn bị dự án

## Hàng chờ — Giai đoạn thi công kết cấu

## Hàng chờ — Hệ thống kỹ thuật (M&E, đường ray, tín hiệu)

- [x] Lắp đặt đường ray & hệ thống ray liên tục hàn (CWR) — Tây Ban Nha (Madrid) — `duong-ray-madrid`
- [x] Hệ thống cấp điện kéo & đường dây tiếp xúc (third rail/OCS) — Hồng Kông (MTR) — `cap-dien-keo-hong-kong`
- [x] Hệ thống tín hiệu & điều khiển đoàn tàu tự động CBTC — Pháp (Paris Métro Line 14) — `cbtc-phap`
- [x] Hệ thống thông gió & kiểm soát khói trong hầm — Nhật Bản (Tokyo) — `thong-gio-ham-nhat-ban`

## Hàng chờ — Kiểm tra, bàn giao, vận hành

- [x] Chạy thử tích hợp toàn tuyến (integrated testing & commissioning) — Hàn Quốc (Busan) — `chay-thu-busan`
- [x] Đánh giá & cấp chứng nhận an toàn hệ thống trước vận hành — Vương quốc Anh — `chung-nhan-an-toan-anh`
- [x] Đào tạo nhân sự vận hành & bảo trì — Nhật Bản — `dao-tao-van-hanh-nhat-ban`
- [x] Bàn giao dự án & khai thác thương mại giai đoạn đầu — Trung Quốc (Quảng Châu) — `ban-giao-quang-chau`
- [x] Bảo trì dự phòng (preventive maintenance) hệ thống metro đang vận hành — Đức (Munich U-Bahn) — `bao-tri-munich`
- [x] Nâng cấp, mở rộng tuyến metro hiện hữu — Hoa Kỳ (New York) — `nang-cap-new-york`

## Hàng chờ — Chủ đề quản lý & bài học kinh nghiệm chung

- [x] Quản lý rủi ro & vượt ngân sách trong dự án metro lớn — Úc (Sydney Metro) — `quan-ly-rui-ro-sydney`
- [x] Ứng dụng BIM trong thiết kế & thi công metro — Hàn Quốc — `bim-metro-han-quoc`
- [x] An toàn lao động công trường thi công ngầm — Đài Loan (Đài Bắc) — `an-toan-lao-dong-dai-bac`
- [x] Metro không người lái (driverless/automated) — vận hành & bảo trì — Pháp (Paris Métro Line 1) — `metro-khong-nguoi-lai-phap`

## Hàng chờ — Bổ sung (lô 2)

- [x] Chống thấm & hệ thống chống nước ngầm cho vỏ hầm metro — Nga (Moscow) — `chong-tham-ham-moscow`
- [x] Hệ thống thu phí tự động AFC & cổng soát vé — Indonesia (Jakarta MRT) — `he-thong-ve-jakarta`
- [x] Thiết kế đề-pô & khu bảo dưỡng đoàn tàu — Malaysia (Kuala Lumpur) — `de-po-kuala-lumpur`
- [x] Hạ mực nước ngầm & kiểm soát nước khi thi công hố đào sâu — Ấn Độ (Delhi Metro) — `ha-muc-nuoc-ngam-delhi`
- [x] Thiết kế kháng chấn cho kết cấu hầm & ga metro — Thổ Nhĩ Kỳ (Istanbul) — `khang-chan-istanbul`
- [x] Cửa chắn ke ga (Platform Screen Doors) — Các Tiểu vương quốc Ả Rập Thống nhất (Dubai Metro) — `cua-chan-ke-ga-dubai`
- [x] Đánh giá tác động môi trường (ĐTM) cho dự án metro — Philippines (Manila) — `danh-gia-moi-truong-manila`
- [x] Kiểm soát tiếng ồn & rung chấn cho khu dân cư lân cận — Thụy Điển (Stockholm) — `tieng-on-stockholm`
- [x] Thiết kế ga trung chuyển kết nối nhiều tuyến metro — Mexico (Mexico City) — `ga-trung-chuyen-mexico-city`
- [x] Thiết kế tiếp cận cho người khuyết tật trong ga metro — Canada (Toronto) — `tiep-can-nguoi-khuyet-tat-toronto`
- [x] Hệ thống lối thoát hiểm & hành lang nối ngang trong hầm — Ai Cập (Cairo) — `thoat-hiem-ham-cairo`

## Hàng chờ — Bổ sung (lô 3)

- [x] Thi công hầm bằng phương pháp khoan nổ (drill and blast) trong địa chất đá cứng — Na Uy (Oslo) — `khoan-no-ham-oslo`
- [x] Gia cố nền đất yếu bằng cọc đất trộn xi măng (jet grouting) trước khi thi công hầm — Việt Nam (Hà Nội) — `gia-co-nen-dat-ha-noi`
- [x] Thiết kế hệ thống chiếu sáng ga ngầm — Hungary (Budapest) — `chieu-sang-ga-budapest`
- [x] Quản lý giao thông mặt đất trong quá trình thi công ngầm tại đô thị đông đúc — Việt Nam (TP. Hồ Chí Minh) — `quan-ly-giao-thong-tphcm`
- [x] Giám sát sức khỏe kết cấu hầm bằng cảm biến IoT (structural health monitoring) — Qatar (Doha) — `giam-sat-ket-cau-doha`
- [x] Kiểm soát chất lượng thi công (QA/QC) trong dự án metro — Ba Lan (Warsaw) — `qa-qc-metro-warsaw`
- [x] Kiến trúc ga & nghệ thuật công cộng trong thiết kế ga metro — Bồ Đào Nha (Lisbon) — `kien-truc-ga-lisbon`
- [x] Thi công hầm qua địa chất karst (đá vôi hang hốc) — Hy Lạp (Athens) — `dia-chat-karst-athens`
- [x] Thiết kế trụ cầu & kết cấu cầu cạn cho đoạn tuyến trên cao — Chile (Santiago) — `tru-cau-can-santiago`
- [x] Tích hợp metro với quy hoạch phát triển theo định hướng giao thông công cộng (TOD) — Đan Mạch (Copenhagen) — `tod-copenhagen`
- [x] Thi công giao cắt giữa hai tuyến hầm (tunnel crossing) trong đô thị hiện hữu — Séc (Praha) — `giao-cat-ham-prague`
- [x] Đánh giá tuổi thọ & gia cường kết cấu hầm metro cũ — Argentina (Buenos Aires) — `gia-cuong-ham-cu-buenos-aires`
- [x] Chuyển giao công nghệ & đào tạo kỹ sư thi công hầm cho dự án metro đầu tiên của một quốc gia — Bangladesh (Dhaka) — `chuyen-giao-cong-nghe-dhaka`
- [x] Hệ thống thông báo hành khách & thông tin hành trình (PA/PIS) trong ga metro — Peru (Lima) — `he-thong-thong-bao-lima`
- [x] Quản lý chuỗi cung ứng vật tư thi công cho dự án metro — Azerbaijan (Baku) — `chuoi-cung-ung-baku`

## Hàng chờ — Bổ sung (lô 4)

- [x] Thi công hầm bằng phương pháp đào kích ống ngầm (pipe jacking/microtunneling) cho hạ tầng kỹ thuật dọc tuyến metro — Iran (Tehran) — `pipe-jacking-tehran`
- [x] Thiết kế hệ thống thoát nước & bơm chống ngập cho ga ngầm — Ả Rập Xê Út (Riyadh) — `thoat-nuoc-ga-ngam-riyadh`
- [x] Ứng dụng tự động hóa & robot hóa trong thi công hầm metro — Ukraine (Kyiv) — `tu-dong-hoa-thi-cong-kyiv`
- [x] Quản lý giao diện thi công giữa nhiều gói thầu (multi-contract interface management) — Romania (Bucharest) — `giao-dien-goi-thau-bucharest`
- [x] Thiết kế hệ thống điều hòa không khí & làm mát ga ngầm trong khí hậu nóng — Pakistan (Lahore) — `dieu-hoa-ga-ngam-lahore`
- [x] Khảo sát & xử lý di tích khảo cổ phát hiện trong quá trình thi công ngầm — Bulgaria (Sofia) — `khao-co-thi-cong-sofia`
- [x] Tích hợp metro với mạng lưới xe buýt & giao thông phi cơ giới (kết nối last-mile) — Colombia (Medellín) — `ket-noi-last-mile-medellin`
- [x] Quản lý hồ sơ hoàn công & mô hình digital twin phục vụ vận hành metro — Phần Lan (Helsinki) — `digital-twin-helsinki`
- [x] Đào tạo ứng phó sự cố khẩn cấp & diễn tập cứu nạn cho nhân viên vận hành metro — Kazakhstan (Almaty) — `dien-tap-cuu-nan-almaty`
- [x] Thi công hầm qua địa chất đất nhiễm phèn & môi trường ăn mòn hóa học cho vỏ hầm — Ecuador (Quito) — `dia-chat-nhiem-phen-quito`
- [x] Thiết kế hệ thống an ninh & giám sát CCTV thông minh trong ga metro — Uzbekistan (Tashkent) — `an-ninh-cctv-tashkent`
- [x] Quản lý vận hành & chính sách giá vé metro trong giai đoạn đầu khai thác — Panama (Panama City) — `gia-ve-van-hanh-panama`
- [x] Thi công móng & kết cấu ga ngầm ven biển ứng phó nước biển dâng — Algeria (Algiers) — `nen-mong-ven-bien-algiers`
- [x] Giám sát môi trường thi công (bụi, nước thải, chất lượng không khí) tại công trường metro đô thị — Belarus (Minsk) — `giam-sat-moi-truong-minsk`

## Hàng chờ — Bổ sung (lô 5)

- [x] Lựa chọn công nghệ đào hầm theo điều kiện địa chất & đô thị (TBM vs NATM vs Cut & Cover) — Venezuela (Caracas) — `lua-chon-cong-nghe-dao-ham-caracas`
- [x] Thi công tường vây & hố đào sâu bằng phương pháp top-down cho ga ngầm — Cộng hòa Dominica (Santo Domingo) — `tuong-vay-santo-domingo`
- [x] Hệ thống thông tin liên lạc vô tuyến & giám sát trong hầm (tunnel radio/leaky feeder) — Georgia (Tbilisi) — `thong-tin-vo-tuyen-tbilisi`
- [x] Vận hành tàu điện ngầm tự động hoàn toàn cấp độ GoA4 (driverless) — Thụy Sĩ (Lausanne Métro M2) — `tau-tu-dong-goa4-lausanne`
- [x] Thiết kế hệ thống thoát nước mưa & bơm chống ngập cho tuyến hầm metro — Armenia (Yerevan) — `thoat-nuoc-mua-ham-yerevan`
- [x] Quản lý đất đá thải & tái sử dụng vật liệu đào hầm (spoil management) — Bỉ (Brussels) — `quan-ly-dat-thai-brussels`
- [x] Thi công kết nối ga metro với nhà ga sân bay quốc tế — Tunisia (Tunis) — `ket-noi-san-bay-tunis`
- [x] Thiết kế hệ thống chống cháy & vật liệu chịu lửa cho kết cấu hầm, ga ngầm — Nam Phi (Gautrain) — `chong-chay-ket-cau-gautrain`
- [x] Giám sát biến dạng & chuyển vị công trình lân cận trong thi công hầm đô thị — Israel (Tel Aviv) — `giam-sat-bien-dang-tel-aviv`
- [x] Đào tạo nhân sự vận hành & chuyển giao công nghệ sau khi hoàn thành tuyến metro đầu tiên — Georgia (Tbilisi) — `chuyen-giao-cong-nghe-tbilisi`
- [x] Ứng dụng GIS & BIM trong quản lý tài sản hạ tầng metro sau vận hành — Bỉ (Brussels) — `gis-bim-quan-ly-brussels`
- [x] Thiết kế hệ thống chiếu sáng khẩn cấp & biển báo chỉ dẫn thoát hiểm trong ga ngầm — Israel (Tel Aviv) — `chieu-sang-khan-cap-tel-aviv`

## Hàng chờ — Bổ sung (lô 6)

- [x] Thiết kế hệ thống ray nổi (Floating Slab Track) cách ly rung động cho đoạn hầm qua khu vực nhạy cảm — Tây Ban Nha (Barcelona) — `cach-chan-duong-ray-barcelona`
- [x] Công nghệ phanh tái sinh & hiệu quả năng lượng cho đoàn tàu metro — Trung Quốc (Bắc Kinh) — `phanh-tai-sinh-beijing`
- [x] Thiết kế & bảo trì hệ thống thang cuốn, thang máy trong ga metro — Nga (Saint Petersburg) — `thang-cuon-thang-may-saint-petersburg`
- [x] Mô phỏng lưu lượng hành khách & quản lý đám đông giờ cao điểm trong ga metro — Nhật Bản (Osaka) — `mo-phong-luu-luong-osaka`
- [x] Sản xuất & vận chuyển đốt hầm bê tông đúc sẵn (precast tunnel segments) — Ý (Milan) — `doan-ham-duc-san-milan`
- [x] An ninh mạng (cybersecurity) cho hệ thống SCADA & tín hiệu điều khiển tàu metro — Hàn Quốc (Daegu) — `an-ninh-mang-scada-daegu`
- [x] Truyền thông cộng đồng & quản lý tác động xã hội trong thi công metro đô thị — Canada (Montreal) — `truyen-thong-cong-dong-montreal`
- [x] Ứng phó sự cố ngập nước khẩn cấp & hệ thống kiểm soát lũ trong hầm đang vận hành — Hà Lan (Rotterdam) — `ung-pho-ngap-nuoc-ham-rotterdam`
- [x] Tích hợp hệ thống metro với mạng đường sắt quốc gia liên vùng (regional/intercity rail interchange) — Đức (Berlin) — `tich-hop-duong-sat-lien-vung-berlin`
- [x] Logistics thi công trong không gian đô thị chật hẹp (xử lý đất thải, tập kết vật tư) — Pháp (Lyon) — `logistics-thi-cong-lyon`
- [x] Đánh giá tuổi thọ công trình & lập kế hoạch thay thế thiết bị theo chu kỳ (life-cycle asset management) — Vương quốc Anh (Glasgow) — `chu-ky-thay-the-thiet-bi-glasgow`
- [x] Mở rộng giao thông công cộng kết hợp chuyển đổi hạ tầng đường sắt cũ (urban rail conversion) — Nigeria (Lagos) — `chuyen-doi-ha-tang-lagos`

## Hàng chờ — Bổ sung (lô 7)

- [ ] Ứng dụng trí tuệ nhân tạo (AI) trong bảo trì dự báo đoàn tàu metro — Hàn Quốc (Incheon) — `ai-bao-tri-du-bao-incheon`
- [ ] Thiết kế quảng trường & lối vào ga metro trên mặt đất (station entrance/plaza design) — Ý (Naples) — `quang-truong-ga-naples`
- [ ] Vé điện tử liên thông đa phương thức MaaS (Mobility as a Service) cho hệ thống metro — Vương quốc Anh (Newcastle) — `maas-ve-dien-tu-newcastle`
- [ ] Thi công hầm vượt sông bằng TBM đường kính lớn (large-diameter river-crossing TBM) — Hoa Kỳ (Washington D.C.) — `tbm-duong-kinh-lon-washington`
- [ ] Ứng dụng năng lượng tái tạo & tiết kiệm năng lượng cho hệ thống metro — Canada (Vancouver) — `nang-luong-tai-tao-vancouver`
- [ ] Kiểm soát tiếng ồn & cách âm trong toa tàu metro (train interior acoustics) — Nga (Novosibirsk) — `cach-am-toa-tau-novosibirsk`
- [ ] Quản lý cấp phép & phê duyệt pháp lý liên ngành cho dự án metro — Brazil (Rio de Janeiro) — `cap-phep-phap-ly-rio-de-janeiro`
- [ ] Kiểm soát lún sụt nền đất do khai thác nước ngầm quá mức khi thi công metro — Trung Quốc (Thành Đô) — `lun-sut-dat-chengdu`
- [ ] Hệ thống quản lý tòa nhà ga tích hợp tiết kiệm năng lượng (BMS) — Hy Lạp (Thessaloniki) — `bms-ga-thessaloniki`
- [ ] Đào tạo chuyển giao vận hành cho dự án metro vốn ODA/vay quốc tế — Ấn Độ (Mumbai) — `chuyen-giao-oda-mumbai`
- [ ] Thi công hầm metro gần hạ tầng ngầm hiện hữu dày đặc (utility-dense proximity tunneling) — Bồ Đào Nha (Porto) — `ha-tang-ngam-day-dac-porto`
- [ ] Tích hợp metro với khu cảng biển & công nghiệp (port-industrial zone integration) — Ukraine (Kharkiv) — `ket-noi-cang-cong-nghiep-kharkiv`
- [ ] Kiến trúc ga ngầm sâu kiểu Liên Xô (deep-level Soviet-style metro station architecture) — Triều Tiên (Bình Nhưỡng) — `kien-truc-ga-sau-pyongyang`
- [ ] Thi công ga metro kết hợp trung tâm thương mại ngầm (underground retail integration) — Tây Ban Nha (Valencia) — `trung-tam-thuong-mai-ngam-valencia`
