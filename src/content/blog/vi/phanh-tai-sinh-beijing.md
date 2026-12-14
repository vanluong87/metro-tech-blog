---
title: "Phanh tái sinh & hiệu quả năng lượng cho đoàn tàu metro: Kinh nghiệm từ Bắc Kinh"
description: "Mỗi lần đoàn tàu metro giảm tốc để vào ga, một lượng năng lượng động học rất lớn có thể bị lãng phí dưới dạng nhiệt — hoặc được thu hồi lại. Bài viết giới thiệu nguyên lý phanh tái sinh (regenerative braking) và cách mạng lưới tàu điện ngầm Bắc Kinh ứng dụng công nghệ này để tiết kiệm năng lượng."
lang: "vi"
date: 2026-12-14
country: "Trung Quốc"
tags: ["phanh tái sinh", "hiệu quả năng lượng", "đoàn tàu metro", "Bắc Kinh"]
draft: false
heroImage: "/images/blog/phanh-tai-sinh-beijing.svg"
heroImageAlt: "Sơ đồ nguyên lý phanh tái sinh: động cơ kéo chuyển thành máy phát, năng lượng truyền qua đường dây tiếp xúc tới tàu khác hoặc bộ lưu trữ"
---

## Năng lượng phanh đi đâu?

Một đoàn tàu metro chở hàng trăm hành khách có khối lượng rất lớn, và trong vận hành đô thị, nó liên tục tăng tốc rời ga rồi phanh để dừng ở ga tiếp theo — chu kỳ này lặp lại sau mỗi 1-2 km. Theo nguyên lý vật lý cơ bản, động năng mà đoàn tàu tích lũy khi tăng tốc phải được triệt tiêu khi phanh. Với hệ thống phanh cơ khí truyền thống (phanh ma sát bằng má phanh), toàn bộ năng lượng này chuyển hóa thành nhiệt và tiêu tán ra môi trường — vừa lãng phí, vừa làm mòn nhanh các bộ phận cơ khí. Trong một mạng lưới metro có tần suất chạy tàu dày đặc như Bắc Kinh, tổng năng lượng bị lãng phí theo cách này trên quy mô toàn hệ thống là rất đáng kể, và đây chính là lý do ngành đường sắt đô thị chuyển sang phanh tái sinh.

## Nguyên lý phanh tái sinh

Ý tưởng cốt lõi của phanh tái sinh là đảo ngược vai trò của động cơ kéo: khi tàu đang chạy, động cơ điện kéo bánh xe quay; khi cần phanh, hệ thống điều khiển chuyển động cơ sang chế độ máy phát điện, để chính chuyển động quay của bánh xe (tức động năng của đoàn tàu) làm quay rotor động cơ và sinh ra dòng điện, thay vì dùng má phanh ma sát. Lực cản sinh ra trong quá trình phát điện này chính là lực hãm tàu. Dòng điện tái sinh được đưa ngược trở lại đường dây tiếp xúc (third rail hoặc OCS) để cấp cho các đoàn tàu khác đang tăng tốc trên cùng tuyến, hoặc — nếu không có tàu nào cần điện tại thời điểm đó — được dẫn vào hệ thống lưu trữ năng lượng hoặc điện trở hãm.

## Ba hướng xử lý năng lượng tái sinh

- **Chia sẻ trực tiếp giữa các đoàn tàu (tàu-tàu)**: nếu một tàu đang phanh và một tàu khác đang tăng tốc cùng lúc trên cùng phân đoạn cấp điện, năng lượng tái sinh gần như được truyền thẳng, hiệu suất thu hồi cao nhất và không cần thiết bị trung gian phức tạp.
- **Hệ thống lưu trữ năng lượng tại trạm biến áp**: khi không có tàu nào cần điện ngay lúc đó, năng lượng dư được nạp vào siêu tụ điện (supercapacitor) hoặc pin lắp đặt tại trạm biến áp kéo, rồi xả ra khi có tàu tăng tốc sau đó — giải pháp này phổ biến ở các tuyến có mật độ chạy tàu không đều.
- **Điện trở hãm (braking resistor)**: khi năng lượng dư không thể chia sẻ hay lưu trữ, nó được tiêu tán qua điện trở dưới dạng nhiệt — đây là phương án dự phòng, không mang lại lợi ích tiết kiệm nhưng vẫn cần thiết để đảm bảo an toàn phanh trong mọi tình huống.

## Những yếu tố quyết định hiệu quả thu hồi năng lượng

Hiệu quả thực tế của phanh tái sinh phụ thuộc vào nhiều yếu tố vận hành, không chỉ vào thiết kế đoàn tàu. Mật độ và lịch chạy tàu càng dày, khả năng có tàu khác đang tăng tốc để "nhận" năng lượng tái sinh càng cao. Khoảng cách giữa các ga và địa hình tuyến (nhiều đoạn dốc, nhiều điểm dừng) cũng ảnh hưởng tới tần suất phanh-tăng tốc. Ngoài ra, hệ thống điều khiển đoàn tàu tự động (ATO/CBTC) có thể được lập trình để tối ưu hóa biểu đồ chạy tàu sao cho các đoàn tàu tăng tốc và phanh đồng bộ hơn trên cùng khu vực cấp điện, qua đó tăng tỷ lệ năng lượng tái sinh được sử dụng trực tiếp thay vì lãng phí qua điện trở hãm.

## Kinh nghiệm của Bắc Kinh

Mạng lưới tàu điện ngầm Bắc Kinh là một trong những hệ thống metro có quy mô và tần suất vận hành thuộc hàng lớn nhất thế giới, với hàng trăm đoàn tàu hoạt động liên tục mỗi ngày. Với quy mô như vậy, việc trang bị phanh tái sinh cho đoàn tàu và tối ưu hóa khả năng chia sẻ năng lượng giữa các tàu mang lại lợi ích tiết kiệm điện năng cộng dồn rất lớn trên toàn mạng lưới. Các tuyến có đoàn tàu đời mới tại Bắc Kinh, cũng như nhiều hệ thống metro lớn khác ở Trung Quốc, đều áp dụng phanh tái sinh như một tiêu chuẩn kỹ thuật bắt buộc, kết hợp với các giải pháp lưu trữ năng lượng tại trạm biến áp cho những phân đoạn tuyến có mật độ chạy tàu thấp hơn, nhằm nâng cao tỷ lệ năng lượng được tái sử dụng thay vì tiêu tán.

## Bài học rút ra

Phanh tái sinh là ví dụ rõ ràng cho thấy hiệu quả năng lượng trong vận hành metro không chỉ nằm ở thiết kế đoàn tàu đơn lẻ, mà còn phụ thuộc vào cách toàn bộ hệ thống — lịch chạy tàu, cấu hình cấp điện, và các giải pháp lưu trữ bổ sung — được tổ chức để năng lượng tái sinh có nơi "đi đến" thay vì bị lãng phí qua điện trở hãm. Với các hệ thống có mật độ vận hành cao như Bắc Kinh, đầu tư vào khả năng chia sẻ và lưu trữ năng lượng tái sinh mang lại hiệu quả tiết kiệm tương xứng với quy mô vận hành, và đây là một hạng mục ngày càng được chú trọng trong thiết kế đoàn tàu và hệ thống cấp điện kéo của các dự án metro mới.
