# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh ngã tư ban đêm, mặt đường ẩm và phản chiếu đèn pha nhưng không thấy hạt mưa rơi hay sương mù rõ rệt như kịch bản S-01. Xe buýt bus #1 nằm chắn ngang vạch vàng kép giữa đường, người đi bộ person #3 đi ngay trước thân xe buýt, xung quanh không thấy xe nào khác.
- Nhận xét nhãn: Box và mask của bus #1 (vis=0.99) và person #3 (vis=1.00) bám sát vật thể. Có 14 đối tượng ẩn (visibility=0.0) bị che hoàn toàn sau xe buýt, nên bỏ qua khi huấn luyện.
- Cần cải thiện kịch bản: Tăng hiệu ứng hạt mưa rơi và sương mù nhẹ cho đúng thông số thời tiết; thêm xe chạy ở các làn bên cạnh và thêm người đi bộ ló ra từ sau xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường phố đêm sát tường gạch xám bên phải, mặt đường ướt bóng nhưng thiếu hạt mưa rơi. Xe buýt bus #1 đặt chưa hợp lý: bánh sau đè lên vỉa hè trái và tán cây ven đường đâm xuyên qua góc trên bên trái thân xe; person #3 đi gần đầu xe buýt.
- Nhận xét nhãn: Box bus #1 (vis=0.94) và person #3 (vis=1.00) khớp tốt, phần tán cây che góc xe buýt đã được trừ khỏi mask.
- Cần cải thiện kịch bản: Kiểm tra vùng hợp lệ trên mặt đường để xe buýt không đè vỉa hè hay xuyên cây; bổ sung xe khác trong khung hình vì hiện có tới 39 object ẩn phía sau nhưng mặt đường lại trống.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ ban đêm có đèn tín hiệu phía xa, mặt đường hơi ẩm nhưng không thấy mưa rơi. Xe buýt bus #1 chắn ngang giữa ngã tư, person #3 (vẫn cùng mẫu nhân vật với ảnh 01, 02) đi phía trước thân xe, không có xe con hay người đi bộ nào khác.
- Nhận xét nhãn: Mask và box của bus #1 (vis=0.99) và person #3 (vis=1.00) chính xác, sát viền.
- Cần cải thiện kịch bản: Đổi ngoại hình và trang phục cho người đi bộ, thay đổi góc chắn của xe buýt thay vì chỉ vuông góc; thêm xe con ở làn đối diện hoặc phía trước theo đúng S-01.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đường đêm có tường gạch xám tương tự ảnh 02. Xe buýt bus #1 chắn ngang đường, phần đuôi đè lên vỉa hè trái sát gốc cây; person #3 đi sát mép vỉa hè trước đuôi xe buýt; bên phải có car #16 đang chạy tới. Vẫn không thấy hạt mưa rơi.
- Nhận xét nhãn: Cả 3 đối tượng (bus #1 vis=0.93, person #3 vis=1.00, car #16 vis=1.00) đều có box và mask sát vật, không sót đối tượng nào nhìn thấy.
- Cần cải thiện kịch bản: Dịch bus #1 vào đúng lòng đường để không leo vỉa hè; đổi sang tuyến phố khác để đỡ lặp nền tường xám.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Camera đứng rất gần bus #1 nên xe chiếm gần hết khung hình, đầu xe chạm sát chậu hoa trên vỉa hè phải. Người đi bộ person #3 đi trước giữa thân xe. Xa phía bên phải có một xe buýt đỏ nhỏ nhưng bị che phần lớn, nền trời tối nhưng không có mưa.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.99) và person #3 (vis=1.00) chuẩn. Riêng car #4 có vis=0.01 (77x5 px) chỉ là một khe mảnh dưới gầm xe buýt nên lọc bỏ. Xe buýt đỏ ở xa bên phải chưa có nhãn.
- Cần cải thiện kịch bản: Đặt ngưỡng lọc visibility >= 0.15 hoặc theo diện tích tối thiểu để bỏ nhãn gầm xe như car #4; giữ khoảng cách camera tới xe buýt ổn định tầm 10-12 m.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường phố ban đêm trước khu nhà dân, mặt đường hơi ẩm, không thấy mưa hay sương mù. Xe buýt bus #1 chắn ngang đường với đầu xe sát mép vỉa hè phải; person #3 đi gần đầu xe buýt; không có phương tiện nào khác.
- Nhận xét nhãn: Box và mask bus #1 (vis=0.98) và person #3 (vis=1.00) sát vật, không bị sót hay lệch.
- Cần cải thiện kịch bản: Bổ sung thêm xe lưu thông và người đi bộ thứ hai bị che một phần sau xe buýt; tăng hiệu ứng hạt mưa và vệt nước trên đường.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Giao lộ ban đêm, mặt đường ẩm nhẹ, chưa thấy mưa rơi. Xe buýt bus #1 chắn ngang đường, phần đuôi hơi chạm vỉa hè trái; car #12 xuất hiện bên trái và person #3 đi trước thân xe buýt. Dưới gầm xe buýt ló một phần car #7.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.99), person #3 (vis=1.00) và car #12 (vis=0.94, hơi cắt mép trái) đều ổn. Còn car #7 (vis=0.18, 82x18 px) chỉ thấy phần gầm và lốp dưới gầm xe buýt, nên cân nhắc lọc hoặc đánh dấu bị che nặng.
- Cần cải thiện kịch bản: Tránh để xe con nằm kẹt ngay sau thân xe buýt theo góc nhìn ngang như vậy; thêm hiệu ứng mưa rơi rõ hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Ảnh được sinh bên trong hầm chui có cột bê tông và tường gạch trắng, ánh sáng đèn trần mạnh và mặt đường phản chiếu bóng. Bối cảnh này sai so với kịch bản S-01 (đêm mưa ngoài trời) vì trong hầm không có trời và mưa. Xe buýt bus #1 chắn ngang cả hai làn hầm, person #3 đi sát đuôi xe.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.99) và person #3 (vis=1.00) bám sát vật. Riêng car #2 (vis=0.03, 38x9 px) chỉ là vệt nhỏ dưới gầm xe buýt, cần lọc bỏ khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn trong hầm kín khỏi tập tọa độ của kịch bản S-01 ngoài trời mưa.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố đêm trước tòa nhà trắng có cục nóng điều hòa, mặt đường hơi ẩm nhưng không thấy mưa rơi. Xe buýt bus #1 có phần đầu leo hẳn lên vỉa hè bên phải; person #3 đi ngay trước phần đầu xe buýt; không có xe khác.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.99) và person #3 (vis=1.00) có box và mask chính xác.
- Cần cải thiện kịch bản: Giới hạn vị trí spawn xe buýt nằm gọn trong lòng đường, không leo vỉa hè; bổ sung thêm xe con phía trước hoặc ngược chiều.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong ban đêm ở khu ngoại ô, mặt đường khá khô, không thấy mưa. Xe buýt bus #1 nằm chắn ngang đường với đầu xe lao lên bãi cỏ bên phải sát ngôi nhà; person #3 đi bộ gần phía đuôi xe.
- Nhận xét nhãn: Box và mask của bus #1 (vis=0.98) và person #3 (vis=1.00) sát vật, không thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc hướng và vị trí xe buýt theo làn đường thực tế thay vì đâm lên bãi cỏ; tăng độ ướt mặt đường và hạt mưa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường phố đêm dọc tường gạch đỏ và hàng cây, ánh sáng đèn đường chiếu xuống mặt đường hơi bóng nhưng không có mưa rơi. Xe buýt bus #1 chắn ngang đường (đầu xe chạm mép vỉa hè phải), person #3 đi trước thân xe, không có xe khác.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.99) và person #3 (vis=1.00) sạch, sát biên.
- Cần cải thiện kịch bản: Tăng mật độ xe chạy tự do (hiện chỉ có 1 xe ẩn) và thêm người đi bộ trên vỉa hè hoặc khuất sau xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố đêm trước khu chung cư cao tầng, bus #1 ở khá gần camera và chắn gần hết bề ngang đường; person #3 đi ở phía đuôi xe. Không thấy mưa rơi hay sương mù.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.98) và person #3 (vis=1.00) có box và mask chính xác, không thấy vật thể nào bị bỏ sót.
- Cần cải thiện kịch bản: Giữ khoảng cách camera xa hơn một chút để thấy thêm bối cảnh giao lộ; thêm hạt mưa và xe khác xung quanh.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đoạn đường có tường gạch xám bên phải và hàng rào gạch bên trái (giống ảnh 02, 04). Xe buýt bus #1 chắn ngang đường, đầu xe sát tường phải; person #3 đi trước xe; bên trái lộ một phần đầu car #17 và dưới gầm xe buýt có car #2. Không thấy mưa rơi.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.99) và person #3 (vis=1.00) chuẩn. Với car #17 (vis=0.27, 23x29 px) bị che phần lớn sau đuôi xe buýt nhưng vẫn nhận ra được nên giữ làm ca che khuất; còn car #2 (vis=0.03, 80x6 px) quá mảnh dưới gầm xe, nên lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ các box có visibility < 0.1 hoặc chiều cao < 15 px; thay đổi vị trí spawn để tránh lặp cảnh tường xám.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Vẫn là đoạn đường tường gạch xám bên phải, mặt đường ẩm nhẹ nhưng không có mưa rơi. Xe buýt bus #1 đè nhẹ lên vỉa hè trái; person #3 đi phía trước thân xe; bên phải có car #14 đang chạy cắt ngang.
- Nhận xét nhãn: Cả 3 đối tượng (bus #1 vis=0.99, person #3 vis=1.00, car #14 vis=0.97) đều có mask và box sát vật, chất lượng nhãn tốt.
- Cần cải thiện kịch bản: Đặt bus #1 đúng phần đường xe chạy để không leo vỉa hè trái; thêm mưa rơi và đa dạng hóa người đi bộ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường tường gạch xám bên phải. Xe buýt bus #1 chắn ngang đường và hơi đè mép vỉa hè trái; person #3 đi sát đầu xe buýt; không thấy xe khác dù có tới 41 object ẩn.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.98) và person #3 (vis=1.00) gán sát vật, không có nhãn rác.
- Cần cải thiện kịch bản: Giảm tỷ lệ lặp đoạn đường tường xám; phân bố lại xe tự do ra hai bên đường thay vì dồn hết ra phía sau xe buýt bị che khuất.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường phố đêm trước khu nhà dân và ghế đá công viên bên phải. Xe buýt bus #1 chắn ngang đường (đầu xe chạm mép vỉa hè phải); có 2 người đi bộ là person #3 đi trước đầu xe buýt và person #7 đứng trên vỉa hè phải. Không thấy hạt mưa.
- Nhận xét nhãn: Cả bus #1 (vis=0.98), person #3 (vis=1.00) và person #7 (vis=1.00) đều có box và mask chính xác, rất sát.
- Cần cải thiện kịch bản: Điểm cộng là có thêm người đi bộ khác (person #7), nhưng vẫn cần thêm tình huống người thứ hai ló ra từ sau xe buýt và tăng hiệu ứng mưa/sương.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường phố đêm gần cầu vượt và tường gạch, mặt đường ẩm có vệt phản chiếu đèn nhưng không thấy mưa rơi. Xe buýt bus #1 nằm gần camera, chắn ngang đường; person #3 đi gần phía đuôi xe buýt; không có xe khác.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.98) và person #3 (vis=1.00) bám sát vật thể.
- Cần cải thiện kịch bản: Thêm xe con và người đi bộ khác để tăng mật độ giao thông; bật hiệu ứng mưa rơi rõ rệt hơn.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường phố đêm gần hàng rào trắng và cây xanh bên phải. Xe buýt bus #1 chắn ngang đường từ vỉa hè trái sang vỉa hè phải; person #3 đi ngay trước thân xe; mặt đường ướt nhẹ, thiếu hạt mưa và không có xe khác.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.99) và person #3 (vis=1.00) gán chuẩn, sát viền.
- Cần cải thiện kịch bản: Thêm xe lưu thông phía trước hoặc bên cạnh và đa dạng hóa tư thế, trang phục người đi bộ.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư ban đêm có đèn đỏ hai bên, mặt đường ẩm nhẹ, không thấy mưa rơi. Xe buýt bus #1 chắn ngang vạch dừng, person #3 đi ngay trước thân xe buýt; toàn ngã tư vắng tanh không có xe khác.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.99) và person #3 (vis=1.00) có mask và box chính xác.
- Cần cải thiện kịch bản: Bổ sung xe dừng đèn đỏ hoặc xe cắt ngang ngã tư để cảnh giao lộ tự nhiên hơn; thêm mưa rơi.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đường phố đêm dưới gầm cầu vượt. Xe buýt bus #1 chắn ngang đường với đầu xe đâm sát trụ cầu bê tông trên vỉa hè phải; person #3 đi trước đầu xe buýt; không thấy mưa rơi và không có xe khác.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.99) và person #3 (vis=1.00) bám sát vật.
- Cần cải thiện kịch bản: Đặt xe buýt cách trụ cầu và vỉa hè một khoảng an toàn; thêm xe khác và tăng hiệu ứng mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư dưới cầu vượt ban đêm, không thấy mưa rơi. Xe buýt bus #1 chắn ngang đường, person #3 đi gần đuôi xe, bên trái có car #4 bị đuôi xe buýt che một phần. Dưới gầm xe buýt có một chấm rất nhỏ của car #2.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.98), person #3 (vis=1.00) và car #4 (vis=0.58) gán rất tốt, kể cả phần car #4 bị che. Tuy nhiên car #2 (vis=0.00, 6x2 px) là nhãn lỗi siêu nhỏ, cần lọc bỏ.
- Cần cải thiện kịch bản: Bật bộ lọc hậu kỳ loại bỏ các đối tượng có visible_pixels quá nhỏ hoặc visibility < 0.1; bổ sung hạt mưa.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Ảnh sinh trong hầm chui (cột bê tông trái, tường gạch trắng phải, đèn trần), sai bối cảnh trời mưa ngoài trời của S-01. Đuôi bus #1 bị khuất sau vách hầm bên trái; person #3 đi trước đầu xe buýt.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.86) và person #3 (vis=1.00) được gán mask và box sát phần nhìn thấy, tính visibility hợp lý.
- Cần cải thiện kịch bản: Không spawn kịch bản S-01 (đêm mưa) bên trong hầm kín.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường phố đêm gần cầu vượt và khu dân cư bên phải. Xe buýt bus #1 chắn ngang đường, phần đầu đè lên vỉa hè phải; person #3 đi ở giữa phía trước xe; mặt đường ẩm nhẹ nhưng không thấy mưa rơi, không có xe khác.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.98) và person #3 (vis=1.00) gán chuẩn, sát vật.
- Cần cải thiện kịch bản: Tránh để đầu xe buýt leo vỉa hè; tăng mật độ xe và người đi bộ, thêm mưa rơi.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Ảnh sinh trong hầm ngầm và bị lỗi vật lý nặng: xe buýt bus #1 bị đặt xuyên thẳng qua cột bê tông lớn giữa hầm, còn person #3 đứng sát chân cột đó. Ngoài ra trong hầm cũng không có mưa hay sương như kịch bản S-01.
- Nhận xét nhãn: Về mặt kỹ thuật thì mask bus #1 (vis=0.66) tách đôi theo cột và person #3 (vis=1.00) bám sát người, nhưng đây là ảnh lỗi do va chạm xuyên vật thể nên cần loại bỏ khỏi tập dữ liệu.
- Cần cải thiện kịch bản: Kiểm tra va chạm (collision check) khi spawn bus #1 và loại bỏ toàn bộ các điểm spawn trong hầm ngầm.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ ban đêm có vạch qua đường cho người đi bộ, mặt đường hơi ẩm nhưng thiếu hạt mưa. Người đi bộ person #3 đi dọc gần vạch qua đường trước bus #1; phía trước đầu xe buýt lộ một phần car #6.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.99), person #3 (vis=1.00) và car #6 (vis=0.46) gán chính xác. Tuy nhiên car #2 (vis=0.00, 3x3 px) ngay sát bánh sau xe buýt là nhãn nhiễu siêu nhỏ, cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ các instance có visibility < 0.1 hoặc kích thước < 15 px; tăng hiệu ứng mưa rơi.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường đêm dưới cầu vượt (tương tự ảnh 20). Xe buýt bus #1 chắn ngang đường với đầu xe đè lên vỉa hè phải; person #3 đi trước thân xe; phía xa bên trái dưới gầm cầu có 1 xe con rất nhỏ (car #4). Không thấy mưa rơi.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.99) và person #3 (vis=1.00) chuẩn. Còn car #4 (vis=1.00, 9x4 px) ở quá xa và quá nhỏ (dưới ngưỡng 20x20 px), nên lọc bỏ khi huấn luyện.
- Cần cải thiện kịch bản: Lọc bỏ box quá nhỏ theo kích thước pixel; không để xe buýt đè vỉa hè; bổ sung mưa và xe ở cự ly gần hơn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Lối vào hoặc ra hầm chui ban đêm với vách tối lớn bên trái che mất phần đuôi bus #1, đầu xe buýt sát vỉa hè phải; person #3 đi trước đuôi xe buýt. Bối cảnh tối và kín, không thấy mưa hay sương mù.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.80) và person #3 (vis=1.00) bám sát phần nhìn thấy, không có nhãn thừa.
- Cần cải thiện kịch bản: Hạn chế spawn ở đoạn lối hầm có vách tường che khuất lớn một bên; chuyển ra đường phố mở có mưa rơi rõ rệt.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố đêm trước khu chung cư, mặt đường ẩm nhẹ nhưng không thấy hạt mưa. Xe buýt bus #1 chắn ngang đường; person #3 đi trước đầu xe buýt và bên phải vỉa hè có thêm person #29 đang đứng. Không có xe con nào.
- Nhận xét nhãn: Cả bus #1 (vis=0.98), person #3 (vis=1.00) và person #29 (vis=1.00) đều có box và mask chính xác, sát người.
- Cần cải thiện kịch bản: Tận dụng thêm nhiều người đi bộ với ngoại hình khác nhau (như person #29), đặc biệt cho người bước ra từ sau xe buýt; thêm xe con và mưa rơi.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư ban đêm có cột đèn giao thông, mặt đường ẩm nhẹ, không thấy mưa rơi. Xe buýt bus #1 chắn ngang đường với đầu xe chạm sát cột đèn bên phải; person #3 đi trước thân xe; không có xe khác.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.98) và person #3 (vis=1.00) sạch, sát biên.
- Cần cải thiện kịch bản: Đặt xe buýt tránh sát cột đèn hay vỉa hè; bổ sung xe con và người đi bộ bị che một phần theo kịch bản S-01.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đoạn đường tường gạch xám bên phải và hàng rào bên trái (giống ảnh 02, 04, 13, 14, 15). Xe buýt bus #1 chắn ngang đường và đầu xe chạm mép vỉa hè phải; person #3 đi trước đầu xe; dưới gầm xe buýt lộ một phần car #2. Không thấy mưa rơi.
- Nhận xét nhãn: Nhãn bus #1 (vis=0.98) và person #3 (vis=1.00) chuẩn. Còn car #2 (vis=0.09, 81x11 px) chỉ là dải mảnh gầm xe phía sau, nên lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ nhãn có visibility < 0.1 hoặc chiều cao quá nhỏ; đa dạng hóa tuyến đường thay vì lặp lại đoạn tường xám; tăng hiệu ứng mưa.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Thời tiết và bối cảnh chưa đúng kịch bản S-01: dù đặt mưa 42 và sương 12 nhưng gần như cả lô không thấy hạt mưa rơi hay sương mù (chỉ thấy mặt đường hơi ẩm), thậm chí có 4 ảnh (08, 22, 24, 27) bị đặt trong hầm chui nên không có yếu tố thời tiết ngoài trời.
  2. Cách đặt xe buýt và người đi bộ còn đơn điệu và dễ lỗi va chạm: bus #1 luôn là cùng một mẫu xe vàng chắn ngang từ trái sang phải, nhiều ảnh bị đè lên vỉa hè, cây, bồn hoa hoặc xuyên thẳng qua cột bê tông như ảnh 24 (ba18d40f.png). Người đi bộ person #3 ở cả 30 ảnh đều là cùng một nhân vật, luôn đi phía trước xe buýt (vis=1.00) chứ chưa tạo được tình huống người mới ló ra từ sau xe buýt.
  3. Mật độ giao thông thưa và còn nhãn nhiễu visibility thấp: đa số ảnh chỉ thấy 1 xe buýt và 1 người đi bộ (các xe khác đều bị che hết sau xe buýt với visibility=0.0), trong khi một vài ảnh lại giữ nhãn rất nhỏ dưới gầm xe hoặc ở quá xa (car #2, car #4 có vis <= 0.09 hoặc kích thước 3x3, 6x2, 9x4 px). Ngoài ra cảnh tường gạch xám bị lặp lại quá nhiều.
- Tình huống còn thiếu:
  - Người đi bộ (nhất là trẻ em) bước ra từ sau xe buýt đang đỗ và bị che khuất một phần.
  - Trời đêm mưa to có hạt mưa, vệt gạt nước và ánh đèn phản chiếu phức tạp trên mặt đường.
  - Sương mù dày đặc hoặc ánh sáng ngược gắt từ mặt trời lúc chiều muộn.
  - Ngõ hẹp ban ngày nhiều xe đỗ hai bên, người đi bộ và xe máy đi xen kẽ.
  - Giờ tan tầm đông đúc nhiều loại xe và người qua đường mang bối cảnh Việt Nam.
- Đề xuất kịch bản cho lần chạy sau:
  - Bật kiểm tra va chạm và giới hạn vùng spawn nằm gọn trong lòng đường cho bus #1, bỏ các tọa độ trong hầm kín khỏi kịch bản mưa ngoài trời; đa dạng góc đặt xe buýt (đỗ chéo hoặc sát lề) thay vì chỉ chắn vuông góc.
  - Dùng nhiều mẫu người đi bộ khác nhau và cho người thứ hai xuất hiện ở trạng thái bị che một phần (visibility tầm 0.3-0.7) ngay sau đầu hoặc đuôi xe buýt.
  - Tăng hiệu ứng hạt mưa, vũng nước và sương mù để hiện rõ trên camera; rải xe chạy tự do ở các làn bên cạnh thay vì dồn hết ra sau xe buýt.
  - Thêm bước lọc hậu xử lý để bỏ các box có visibility < 0.1 hoặc kích thước nhỏ hơn 20x20 px.
