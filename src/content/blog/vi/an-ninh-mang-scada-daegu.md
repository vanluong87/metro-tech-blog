---
title: "An ninh mạng cho hệ thống SCADA & tín hiệu điều khiển tàu metro: Kinh nghiệm từ Hàn Quốc (Daegu)"
description: "Hệ thống SCADA và tín hiệu điều khiển tàu metro ngày càng kết nối mạng rộng hơn, kéo theo rủi ro bị tấn công mạng ảnh hưởng trực tiếp tới an toàn vận hành. Bài viết giới thiệu các nguyên tắc an ninh mạng cho hạ tầng điều khiển metro và cách tiếp cận tại Daegu, Hàn Quốc."
lang: "vi"
date: 2026-12-18
country: "Hàn Quốc"
tags: ["an ninh mạng", "SCADA", "tín hiệu đường sắt", "OT security", "Daegu"]
draft: false
heroImage: "/images/blog/an-ninh-mang-scada-daegu.svg"
heroImageAlt: "Sơ đồ phân vùng an ninh mạng giữa hệ thống SCADA/tín hiệu (OT) và mạng công nghệ thông tin (IT) trong metro"
---

## Vì sao SCADA & tín hiệu metro trở thành mục tiêu an ninh mạng

SCADA (Supervisory Control and Data Acquisition) là hệ thống giám sát và điều khiển trung tâm cho các thiết bị vận hành của metro — cấp điện kéo, thông gió, bơm thoát nước, và phối hợp chặt chẽ với hệ thống tín hiệu điều khiển đoàn tàu. Trong nhiều thập kỷ, các hệ thống này vận hành trên mạng riêng, cách biệt vật lý với mạng văn phòng và Internet nên ít bị xem là mục tiêu tấn công mạng. Tuy nhiên, xu hướng hiện đại hóa — kết nối SCADA với hệ thống bảo trì dự đoán, giám sát từ xa, và các nền tảng quản lý tài sản dựa trên dữ liệu đám mây — khiến ranh giới cách ly đó dần bị thu hẹp. Một khi hệ thống điều khiển vận hành (OT - Operational Technology) có bất kỳ điểm kết nối nào với mạng công nghệ thông tin (IT) hoặc Internet, nó lập tức trở thành mục tiêu tiềm năng, trong khi hậu quả của một cuộc tấn công vào OT nghiêm trọng hơn nhiều so với tấn công vào hệ thống IT thông thường: có thể dẫn tới gián đoạn vận hành, sai lệch tín hiệu điều khiển, hoặc trong trường hợp xấu nhất là ảnh hưởng tới an toàn hành khách.

## Các nguyên tắc an ninh mạng cốt lõi cho hạ tầng OT metro

- **Phân vùng mạng (network segmentation)**: tách biệt mạng SCADA/tín hiệu khỏi mạng IT bằng tường lửa chuyên dụng và vùng đệm phi quân sự hóa (DMZ), chỉ cho phép luồng dữ liệu một chiều hoặc được kiểm soát chặt khi cần trao đổi thông tin giữa hai mạng.
- **Nguyên tắc đặc quyền tối thiểu (least privilege)**: mỗi tài khoản, thiết bị hoặc nhà thầu bảo trì chỉ được cấp quyền truy cập đúng phạm vi công việc, có xác thực đa yếu tố cho truy cập từ xa vào hệ thống OT.
- **Giám sát bất thường liên tục**: hệ thống phát hiện xâm nhập (IDS) chuyên dụng cho giao thức công nghiệp, theo dõi lưu lượng mạng OT để phát hiện hành vi bất thường — ví dụ lệnh điều khiển lạ hoặc truy cập ngoài giờ bảo trì theo lịch.
- **Quản lý vá lỗi thận trọng**: khác với máy tính văn phòng, thiết bị điều khiển công nghiệp (PLC, RTU) không thể cập nhật bản vá ngay lập tức vì rủi ro gián đoạn vận hành, nên cần quy trình kiểm thử bản vá trong môi trường mô phỏng trước khi triển khai thực tế.
- **Kế hoạch ứng phó sự cố & khôi phục**: diễn tập định kỳ kịch bản tấn công mạng vào hệ thống tín hiệu/SCADA, có phương án chuyển sang chế độ vận hành dự phòng (degraded mode) để duy trì an toàn khi hệ thống chính bị nghi ngờ xâm nhập.

## Mối liên hệ giữa an ninh mạng và an toàn vận hành (safety)

Trong ngành đường sắt đô thị, an ninh mạng (security) và an toàn vận hành (safety) ngày càng được nhìn nhận là hai mặt không thể tách rời. Hệ thống tín hiệu CBTC hiện đại, vốn dựa vào liên lạc vô tuyến liên tục giữa tàu và thiết bị mặt đất, được thiết kế theo nguyên tắc fail-safe cho các lỗi kỹ thuật ngẫu nhiên, nhưng một cuộc tấn công mạng có chủ đích lại là mối đe dọa khác về bản chất — kẻ tấn công có thể cố tình khai thác điểm yếu thay vì gây lỗi ngẫu nhiên. Vì vậy, tiêu chuẩn an toàn hệ thống đường sắt hiện nay (như họ tiêu chuẩn IEC 62443 cho an ninh hệ thống tự động hóa công nghiệp) ngày càng được tích hợp song song với các tiêu chuẩn an toàn chức năng truyền thống, đòi hỏi đội ngũ kỹ thuật an toàn và đội ngũ an ninh mạng phối hợp chặt chẽ ngay từ giai đoạn thiết kế hệ thống.

## Cách tiếp cận tại Daegu, Hàn Quốc

Daegu Metro là một trong những hệ thống đường sắt đô thị lâu đời của Hàn Quốc, vận hành từ cuối thập niên 1990 và đã trải qua nhiều đợt nâng cấp hệ thống tín hiệu, giám sát qua các năm. Hàn Quốc nói chung là một trong những quốc gia đi đầu khu vực về hạ tầng công nghệ thông tin và cũng sớm ban hành khung chính sách an ninh mạng cho hạ tầng trọng yếu quốc gia, trong đó giao thông đường sắt đô thị được xếp vào nhóm hạ tầng cần bảo vệ đặc biệt. Theo xu hướng chung của ngành tại Hàn Quốc, các hệ thống như Daegu Metro khi hiện đại hóa SCADA và tín hiệu thường đi kèm với việc xây dựng trung tâm giám sát an ninh mạng chuyên trách cho hạ tầng OT, tách biệt với bộ phận an ninh mạng IT truyền thống, nhằm đảm bảo đội ngũ vận hành có kiến thức chuyên sâu về đặc thù giao thức công nghiệp và yêu cầu thời gian thực của hệ thống điều khiển tàu.

## Bài học kinh nghiệm

An ninh mạng cho SCADA và tín hiệu điều khiển tàu metro không thể áp dụng nguyên xi các giải pháp bảo mật IT thông thường, vì ưu tiên hàng đầu của hệ thống OT là tính sẵn sàng và an toàn vận hành theo thời gian thực, thay vì chỉ bảo mật dữ liệu. Kinh nghiệm quốc tế cho thấy cách tiếp cận hiệu quả là phân vùng mạng rõ ràng, giám sát liên tục dành riêng cho giao thức công nghiệp, và xây dựng năng lực ứng phó sự cố kết hợp giữa đội an toàn vận hành và đội an ninh mạng ngay từ giai đoạn thiết kế hệ thống, chứ không chờ đến khi xảy ra sự cố mới bổ sung.
