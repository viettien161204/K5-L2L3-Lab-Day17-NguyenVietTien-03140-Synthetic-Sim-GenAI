# Ảnh sinh bằng AI

- Model / công cụ: Gemini (tạo ảnh 16:9 góc nhìn dashcam từ trong ô tô).
- Prompt (ghi các prompt đã dùng):
  - Nhóm G1 (g1_01 đến g1_04): dashcam photo from inside a car looking forward on a Vietnamese residential street, child/schoolchild stepping out from behind a parked bus, motorbikes, Vietnamese shop signs and trees, daytime.
  - Nhóm G2 (g2_01 đến g2_04): dashcam photo from inside a car at night in Hanoi during heavy rain, raindrops on windshield, wiper mid-sweep, pedestrians in raincoats and umbrellas crossing wet zebra crosswalk, wet asphalt reflections, city bus and motorbikes.
  - Nhóm G3 (g3_01 đến g3_04): dashcam photo from inside a car on a narrow Vietnamese alley/street in daytime, parked cars along the curb, pedestrians walking, oncoming motorbikes.
  - Nhóm G4 (g4_01 đến g4_03 sương mù, g4_04 ngược sáng): dashcam photo from inside a car on a Vietnamese road in dense morning fog (hoặc strong low-sun backlighting and lens glare), bus and cars ahead, person on roadside.
  - Nhóm G5 (g5_01 đến g5_04): dashcam photo from inside a car at a crowded Vietnamese city intersection during rush hour, city buses, cars, taxis, dense motorbikes, pedestrians crossing on crosswalk.
- Số ảnh sinh ra: 20            Số ảnh giữ lại: 20
- Lỗi thường gặp ở ảnh AI:
  - Chữ tiếng Việt trên biển hiệu cửa hàng, bảng đèn LED trước xe buýt và biển số xe thường bị sai dấu, ghép ký tự vô nghĩa hoặc hơi méo khi nhìn gần.
  - Ở các cảnh đông đúc (nhóm G5) hoặc xa, một số người đi xe máy và người đi bộ phía sau bị nhòe nét hoặc chi tiết tay chân chưa sắc.
  - Một số ảnh tự thêm dòng timestamp giả hoặc logo nhỏ ở góc ảnh.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Điểm hơn: Ảnh AI tái hiện rất sát bối cảnh đường phố Việt Nam thực tế (xe máy dày đặc, ngõ hẹp, áo mưa, nón lá, biển hiệu, xe buýt nội đô). Thời tiết và ánh sáng cũng chân thật hơn hẳn lô CARLA: thấy rõ hạt mưa, nước đọng trên kính, cần gạt nước, sương mù dày và ngược sáng gắt. Ngoài ra người và xe đa dạng, tạo được đúng tình huống trẻ em bước ra từ sau xe buýt mà CARLA đang thiếu.
  - Điểm kém: Ảnh AI không đi kèm ground-truth tự động nên phải tự gán bounding box thủ công (tốn công và dễ nhầm lẫn ở cảnh đông như G5), không có nhãn segmentation hay depth/visibility chính xác như mô phỏng, và khó điều khiển chính xác từng thông số như khoảng cách, góc camera hay tái lập cùng một cảnh theo chuỗi frame.
