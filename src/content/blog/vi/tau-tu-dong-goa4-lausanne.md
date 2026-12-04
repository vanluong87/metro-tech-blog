---
title: "Xây dựng tuyến metro tự động GoA4 ngay từ đầu — Kinh nghiệm từ Lausanne Métro M2 (Thụy Sĩ)"
description: "Khác với việc nâng cấp một tuyến có người lái lên driverless, thiết kế một tuyến metro tự động hoàn toàn (GoA4) ngay từ đầu cho phép tối ưu toàn bộ hạ tầng cho tự động hóa. Bài viết phân tích cách tiếp cận này qua trường hợp Lausanne Métro M2 tại Thụy Sĩ."
lang: "vi"
date: 2026-12-04
country: "Thụy Sĩ"
tags: ["metro không người lái", "GoA4", "driverless", "bánh lốp", "Lausanne Métro"]
draft: false
heroImage: "/images/blog/tau-tu-dong-goa4-lausanne.svg"
heroImageAlt: "Sơ đồ nguyên lý tàu điện bánh lốp tự động GoA4 leo dốc trên tuyến Lausanne Métro M2"
---

## Thiết kế mới cho tự động hóa, thay vì cải tạo tuyến cũ

Phần lớn các tuyến metro driverless trên thế giới ra đời từ việc nâng cấp một tuyến có người lái đang khai thác, đòi hỏi tương thích với kết cấu ga và hạ tầng sẵn có. Lausanne Métro M2 (Thụy Sĩ) đi theo hướng ngược lại: được quy hoạch và thiết kế ngay từ đầu để vận hành ở cấp độ tự động hóa cao nhất (GoA4 - vận hành không người, theo phân loại IEC 62290), không qua giai đoạn trung gian có lái tàu. Cách tiếp cận "sinh ra để tự động" này cho phép kỹ sư tối ưu toàn bộ hệ thống - từ trắc dọc tuyến, loại đoàn tàu, đến bố trí ga - mà không bị ràng buộc bởi những gì một tuyến truyền thống cần cho lái tàu con người.

## Vì sao chọn công nghệ bánh lốp (rubber-tired)?

Một đặc điểm kỹ thuật nổi bật của M2 là sử dụng đoàn tàu bánh lốp chạy trên dầm dẫn hướng bê tông, thay vì bánh thép - ray truyền thống. Công nghệ này (cùng họ với hệ thống VAL đã được ứng dụng tại nhiều thành phố châu Âu) mang lại một số lợi thế quan trọng cho tuyến tự động:

- **Khả năng leo dốc lớn**: độ bám của bánh lốp cao hơn đáng kể so với bánh thép trên ray, cho phép tuyến vượt độ dốc dọc lớn hơn nhiều so với metro bánh sắt thông thường - rất phù hợp với địa hình đồi dốc như Lausanne.
- **Bán kính cong nhỏ hơn**: đoàn tàu bánh lốp có thể đi qua các đường cong gấp hơn, giúp tuyến len lỏi qua địa hình đô thị phức tạp mà không cần đào hầm sâu hoặc kết cấu cầu cạn lớn.
- **Vận hành êm và ổn định**: phù hợp với đoàn tàu ngắn, tần suất chạy cao - đặc trưng của các hệ thống tự động hoàn toàn.

Việc lựa chọn công nghệ bánh lốp ngay từ giai đoạn quy hoạch minh họa rõ lợi ích của thiết kế "sinh ra để tự động hóa": kỹ sư không bị giới hạn bởi tiêu chuẩn đầu máy - toa xe truyền thống, mà có thể chọn giải pháp phù hợp nhất với địa hình và mục tiêu tự động hóa.

## Hạ tầng đồng bộ cho GoA4 ngay từ thiết kế cơ sở

Khi một tuyến được thiết kế GoA4 từ đầu, các hạng mục an toàn bắt buộc cho vận hành không người - cửa chắn ke ga, hệ thống tín hiệu điều khiển đoàn tàu tự động kiểu CBTC, giám sát hành lang chạy tàu, trung tâm điều hành tập trung - được tích hợp vào thiết kế kết cấu ga và hệ thống điện - tín hiệu ngay từ đầu, thay vì phải lắp bổ sung vào công trình đã hoàn thiện. Điều này giúp:

1. Bố trí ga tối ưu cho cửa chắn ke ga mà không bị giới hạn bởi kích thước sảnh ga cũ.
2. Hệ thống tín hiệu và hệ thống điện được thiết kế đồng bộ với đặc tính vận hành của đoàn tàu bánh lốp ngay từ đầu, giảm rủi ro tích hợp giữa các hệ thống từ nhiều thời kỳ khác nhau.
3. Quy trình vận hành, bảo trì và xử lý tình huống khẩn cấp (cháy, sự cố y tế, tàu dừng giữa hầm) được xây dựng cho mô hình không lái tàu ngay từ sổ tay vận hành đầu tiên, không phải viết lại từ quy trình có người lái.

## Vận hành thực tế và bài học

Một tuyến tự động hoàn toàn xây mới vẫn cần trung tâm điều hành (OCC) giám sát toàn tuyến qua camera và dữ liệu hệ thống, có khả năng can thiệp từ xa khi cần. Vai trò nhân sự không biến mất mà tập trung vào giám sát hệ thống, bảo trì dự phòng và xử lý sự cố hiện trường - tương tự các tuyến driverless chuyển đổi khác. Tuy nhiên, kinh nghiệm từ các tuyến được thiết kế GoA4 ngay từ đầu như Lausanne M2 cho thấy chi phí và độ phức tạp tích hợp hệ thống thường thấp hơn đáng kể so với việc chuyển đổi một tuyến đang khai thác, vì không phải vừa thi công vừa duy trì vận hành thương mại, cũng không phải tương thích ngược với hạ tầng cũ.

## Bài học kinh nghiệm

Trường hợp Lausanne Métro M2 cho thấy khi điều kiện cho phép (dự án xây mới hoàn toàn), việc thiết kế tự động hóa GoA4 ngay từ giai đoạn quy hoạch mang lại nhiều lợi thế hơn so với cải tạo sau này: tự do lựa chọn công nghệ đoàn tàu phù hợp với địa hình (như bánh lốp cho địa hình dốc), hạ tầng an toàn được tích hợp đồng bộ, và quy trình vận hành được xây dựng nhất quán cho mô hình không người lái. Đây là bài học quan trọng cho các thành phố đang quy hoạch tuyến metro mới ở địa hình phức tạp: cân nhắc mục tiêu tự động hóa và công nghệ đoàn tàu phù hợp ngay từ bước nghiên cứu tiền khả thi, thay vì để lại như một nâng cấp trong tương lai.
