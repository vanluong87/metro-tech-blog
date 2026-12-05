---
title: "Thiết kế hệ thống thoát nước mưa & bơm chống ngập cho tuyến hầm metro: Kinh nghiệm từ Yerevan"
description: "Nằm trên địa hình cao nguyên dốc, tuyến metro Yerevan phải đối mặt với cả nước tan băng mùa xuân và mưa giông cường độ cao. Bài viết trình bày nguyên lý thiết kế hệ thống thoát nước dọc tuyến hầm và các trạm bơm chống ngập tại cửa hầm."
lang: "vi"
date: 2026-12-05
country: "Armenia"
tags: ["thoát nước", "chống ngập", "tuyến hầm", "Yerevan"]
draft: false
heroImage: "/images/blog/thoat-nuoc-mua-ham-yerevan.svg"
heroImageAlt: "Sơ đồ mặt cắt dọc hệ thống thoát nước và trạm bơm chống ngập trên tuyến hầm metro"
---

## Đặc điểm địa hình và khí hậu đặt ra yêu cầu riêng cho tuyến hầm

Khác với các ga ngầm nằm trên mặt bằng tương đối phẳng, một tuyến hầm metro đi qua địa hình cao nguyên dốc như Yerevan phải xử lý nước theo cả chiều dài tuyến, không chỉ tại một vài điểm lối vào. Vào mùa xuân, nước tan từ lớp băng tuyết tích tụ trên các sườn dốc xung quanh thành phố chảy tràn xuống các khu vực thấp, trong khi vào mùa hè, khu vực này cũng có thể xuất hiện các trận mưa giông cường độ lớn trong thời gian ngắn. Cả hai nguồn nước này đều có thể đổ trực tiếp vào cửa hầm (portal) nếu tuyến không được quy hoạch với các giải pháp thoát nước mặt phù hợp. Vì vậy, với các tuyến hầm đi qua địa hình dốc và khí hậu lục địa cao nguyên tương tự Yerevan, thoát nước không còn là vấn đề cục bộ của một ga mà là bài toán thiết kế xuyên suốt toàn tuyến.

## Thiết kế trắc dọc hầm theo nguyên tắc chữ V

Nguyên tắc cơ bản trong thiết kế trắc dọc (longitudinal profile) của một tuyến hầm dài là tạo độ dốc dạng chữ V, nghĩa là tuyến thấp dần từ hai cửa hầm về một hoặc vài điểm trũng nhất ở giữa tuyến. Thiết kế này giúp nước ngầm thấm qua vỏ hầm và nước bất kỳ lọt vào từ cửa hầm luôn có xu hướng tự chảy về các điểm trũng, nơi bố trí trạm bơm, thay vì đọng rải rác trên toàn tuyến. Với các đoạn hầm quá dài, có thể cần bố trí nhiều điểm trũng trung gian, mỗi điểm có trạm bơm riêng, để tránh cột nước dồn về một điểm duy nhất quá lớn.

## Bảo vệ cửa hầm khỏi nước mặt và nước tan băng

- **Mương chặn nước phía trên cửa hầm (interceptor drain)**: bố trí dọc theo sườn dốc phía trên cửa hầm để thu nước mưa và nước tan băng trước khi chúng chảy tới miệng hầm, dẫn nước này ra hệ thống thoát nước đô thị riêng biệt.
- **Bờ chắn và nền nâng cao tại cửa hầm**: tương tự ngưỡng cửa ga ngầm, cửa hầm cũng cần cao độ nền cao hơn khu vực xung quanh kết hợp bờ chắn tạm thời khi dự báo có mưa lớn hoặc đợt tan băng nhanh bất thường.
- **Rãnh thu nước ngang trước cửa hầm**: thu nước còn sót lại sau các lớp chặn phía trên, tránh để nước tích tụ ngay tại điểm thấp nhất của cửa vào.

## Hệ thống thoát nước dọc theo lòng hầm

- **Rãnh thoát nước dọc đáy hầm (invert drainage channel)**: chạy liên tục theo chiều dài tuyến, thu nước ngầm thấm qua các mối nối vỏ hầm và nước rò rỉ từ hệ thống kỹ thuật, tách biệt hoàn toàn với khoang đi cáp điện và tín hiệu để đảm bảo an toàn.
- **Hố ga trung gian**: bố trí định kỳ theo khoảng cách thiết kế để kiểm tra, thông rửa khi rãnh thoát nước bị lắng cặn theo thời gian.
- **Trạm bơm tại điểm trũng**: mỗi điểm trũng trên trắc dọc tuyến có một trạm bơm với tối thiểu hai bơm hoạt động theo chế độ dự phòng lẫn nhau (duty/standby), đủ công suất xử lý cả nước ngầm rò rỉ thường xuyên và lưu lượng đỉnh khi có mưa lớn hoặc tan băng nhanh.
- **Van một chiều và đường ống xả riêng biệt**: ngăn nước từ hệ thống thoát nước đô thị bên ngoài chảy ngược vào hầm, đặc biệt quan trọng tại các đoạn tuyến có cao độ gần bằng hoặc thấp hơn hệ thống thoát nước mặt đất.

## Giám sát và vận hành trên toàn tuyến

Vì các trạm bơm phân bố rải rác theo chiều dài tuyến, hệ thống SCADA trung tâm cần giám sát đồng thời mực nước tại từng hố bơm, trạng thái hoạt động của từng bơm và tình trạng nguồn điện dự phòng, để nhân viên vận hành có thể phát hiện sớm bất thường tại bất kỳ điểm nào trên tuyến mà không cần kiểm tra trực tiếp. Lịch bảo trì định kỳ cần bao gồm chạy thử bơm, thông rửa rãnh thoát nước và kiểm tra mương chặn nước phía trên cửa hầm trước mùa tan băng và mùa mưa giông mỗi năm.

## Bài học cho các tuyến hầm vùng cao nguyên, địa hình dốc

Kinh nghiệm thiết kế thoát nước cho tuyến hầm tại các đô thị cao nguyên như Yerevan cho thấy cần nhìn nhận thoát nước là một hệ thống liên tục theo chiều dài tuyến, từ việc chặn nước từ bên ngoài cửa hầm, dẫn nước về các điểm trũng theo trắc dọc hình chữ V, đến vận hành bơm và giám sát tập trung — một nguyên tắc có thể áp dụng cho nhiều tuyến metro khác đi qua địa hình đồi núi hoặc có biến động nhiệt độ theo mùa lớn.
