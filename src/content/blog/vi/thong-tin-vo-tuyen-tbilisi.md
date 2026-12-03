---
title: "Hệ thống thông tin liên lạc vô tuyến & giám sát trong hầm metro: Kinh nghiệm cho Tbilisi"
description: "Nguyên lý hoạt động của hệ thống cáp phát xạ (leaky feeder) và mạng ăng-ten phân tán (DAS) phục vụ thông tin liên lạc vô tuyến, điều hành và an toàn trong hầm metro, áp dụng vào điều kiện ga sâu, hầm dài như tại Tbilisi, Georgia."
lang: "vi"
date: 2026-12-03
country: "Georgia"
tags: ["thông tin liên lạc vô tuyến", "leaky feeder", "an toàn hầm", "hệ thống M&E"]
draft: false
heroImage: "/images/blog/thong-tin-vo-tuyen-tbilisi.svg"
heroImageAlt: "Sơ đồ mặt cắt hầm metro với cáp phát xạ chạy dọc trần hầm kết nối đến trạm gốc trên mặt đất"
---

## Vì sao cần hệ thống thông tin liên lạc vô tuyến riêng trong hầm

Sóng vô tuyến thông thường (điện thoại di động, bộ đàm) hầu như không xuyên qua được lớp đất đá và kết cấu bê tông dày quanh hầm metro. Nếu không có giải pháp kỹ thuật riêng, nhân viên vận hành, đội cứu hộ và hành khách sẽ mất liên lạc ngay khi tàu vào hầm — một rủi ro nghiêm trọng khi xảy ra sự cố, cháy hoặc cần sơ tán. Tại các hệ thống metro có ga sâu và hầm dài như Tbilisi, nơi địa hình đồi núi khiến nhiều ga phải đặt sâu dưới mặt đất, nhu cầu duy trì liên lạc liên tục từ đầu đến cuối hầm càng trở nên quan trọng, vì thời gian di chuyển đến nơi an toàn hoặc tới lối thoát hiểm thường dài hơn so với các đoạn tuyến nông.

## Hai công nghệ chính: cáp phát xạ và mạng ăng-ten phân tán

- **Cáp phát xạ (leaky feeder cable)** — một loại cáp đồng trục đặc biệt có các khe hở nhỏ trên lớp vỏ bọc, cho phép tín hiệu vô tuyến "rò" ra ngoài và thu vào dọc theo toàn bộ chiều dài cáp. Cáp được treo dọc trần hoặc vách hầm, đóng vai trò như một ăng-ten kéo dài liên tục, phù hợp với không gian hẹp và dài của hầm metro.
- **Mạng ăng-ten phân tán (DAS – Distributed Antenna System)** — sử dụng nhiều ăng-ten rời đặt cách nhau theo khoảng cách tính toán, kết nối với nhau qua cáp quang hoặc cáp đồng trục tới các bộ khuếch đại tín hiệu. DAS thường cho dung lượng dữ liệu cao hơn, phù hợp để tích hợp đồng thời nhiều dịch vụ (bộ đàm vận hành, mạng di động công cộng, Wi-Fi) trên cùng hạ tầng.

Nhiều hệ thống metro kết hợp cả hai: leaky feeder cho các đoạn hầm chính vì chi phí lắp đặt và bảo trì thấp hơn, DAS cho khu vực ga nơi cần dung lượng và băng thông lớn.

## Thành phần hệ thống và nguyên lý hoạt động

Tín hiệu từ trạm gốc (base station) đặt tại phòng kỹ thuật trên mặt đất hoặc trong ga được khuếch đại và đưa vào cáp phát xạ hoặc hệ ăng-ten qua các bộ lặp (repeater) đặt cách nhau theo khoảng cách phù hợp với suy hao tín hiệu dọc hầm. Hệ thống được thiết kế dự phòng với nguồn điện backup (UPS, máy phát) để đảm bảo vẫn hoạt động khi mất điện lưới — yêu cầu bắt buộc đối với hệ thống liên lạc phục vụ an toàn sinh mạng. Mạng này thường phục vụ đồng thời: bộ đàm của nhân viên vận hành và đội cứu hộ, hệ thống liên lạc khẩn cấp trong hầm, và tùy hệ thống, có thể gồm cả tín hiệu điện thoại di động công cộng cho hành khách.

## Yêu cầu giám sát và tích hợp với hệ thống an toàn

Hệ thống thông tin liên lạc vô tuyến không hoạt động độc lập mà cần tích hợp chặt với trung tâm điều hành (OCC) và hệ thống báo cháy, thông gió khẩn cấp:

- **Giám sát liên tục tình trạng cáp và bộ khuếch đại** để phát hiện sớm hư hỏng, đứt cáp hoặc suy giảm tín hiệu trước khi ảnh hưởng đến vùng phủ sóng.
- **Phân vùng ưu tiên tín hiệu** — trong tình huống khẩn cấp, liên lạc của đội vận hành và cứu hộ phải được ưu tiên tuyệt đối so với lưu lượng dữ liệu thông thường.
- **Thử nghiệm định kỳ vùng phủ sóng** dọc toàn tuyến hầm, đặc biệt tại các điểm nối, khúc cong hoặc khu vực gần ga sâu, nơi suy hao tín hiệu thường lớn hơn.
- **Khả năng tương thích với thiết bị liên lạc của lực lượng cứu hộ bên ngoài** (cảnh sát, cứu hỏa), để các đơn vị này có thể sử dụng chung hạ tầng khi tiếp cận hầm trong tình huống khẩn cấp.

## Bài học kinh nghiệm

Hệ thống cáp phát xạ hoặc DAS là hạ tầng nền tảng, thường bị xem nhẹ so với các hệ thống M&E "nổi bật" hơn như tín hiệu tàu hay cấp điện kéo, nhưng lại quyết định khả năng ứng cứu khi có sự cố. Với các hệ thống có ga sâu như Tbilisi, nơi thời gian tiếp cận nơi an toàn kéo dài hơn mức trung bình, việc thiết kế dự phòng, giám sát chủ động và thử nghiệm định kỳ vùng phủ sóng cần được đưa vào kế hoạch vận hành ngay từ giai đoạn thiết kế, không chỉ bổ sung sau khi hầm đã hoàn thành.
