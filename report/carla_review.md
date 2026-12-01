# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh phố ngã tư lúc tối có đèn đường sáng và mặt đường ướt phản chiếu ánh sáng, nhưng không thấy rõ vệt mưa rơi và sương mù (mưa 42, sương 12 trong S-01 thể hiện quá mờ nhạt). Xe buýt trắng-xanh đỗ chắn ngang vạch vàng kép giữa đường; đầu xe gần sát vỉa hè bên phải và thân xe có cảm giác hơi hở bóng/lơ lửng nhẹ ở phần đầu. Người đi bộ mặc đồ kaki đi ngang phía trước xe buýt ở khoảng giữa đường, hoàn toàn lộ thiên chứ chưa tạo tình huống bị xe buýt che khuất rồi bất ngờ bước ra; khung hình không thấy ô tô khác dù scene có 16 actor.
- Nhận xét nhãn: Chỉ có 2 vật thể hiển thị là `bus #1` (`vis=0.986`, 579×242 px) và `person #3` (`vis=1.0`, 42×128 px); 14 actor còn lại đều bị che/ngoài khung hình (`vis=0.0`). Mask và bounding box bám sát phần nhìn thấy của xe buýt (kể cả gương chiếu hậu nhô ra phải) và người đi bộ, không có vật thể nào trong ảnh bị sót nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt đỗ song song sát mép đường/trạm dừng thay vì quay ngang 90° chắn giữa đường; thêm người đi bộ bước ra từ đầu hoặc đuôi xe buýt (visibility khoảng 0.3–0.7) và bổ sung xe con chạy cùng/ngược chiều trong tầm nhìn camera thay vì để khuất hết.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Lỗi va chạm nghiêm trọng: xe buýt nằm ngang chiếm trọn lòng đường, bánh sau leo lên vỉa hè bên trái và thân xe đâm xuyên trực tiếp qua thân cây và tán lá bên vỉa hè; đầu xe sát tường bê tông bên phải. Ánh sáng đèn đường rọi mặt đường ướt loang bóng nhưng vẫn thiếu hạt mưa rơi rõ rệt; chỉ thấy 1 người đi bộ (`person #3`) bước ngay trước đầu xe buýt (không bị che), vắng bóng hoàn toàn xe cộ xung quanh dù scene spawn tới 41 actor.
- Nhận xét nhãn: `bus #1` (`vis=0.938`, 659×271 px) có mask tách được phần thân cây/tán lá đâm xuyên phía trước, `person #3` (`vis=1.0`, 48×145 px) box và mask khớp sát. Dù nhãn đúng hình học trên ảnh, đây là frame lỗi vật lý nặng (xuyên cây) cần loại bỏ hoặc đánh dấu hỏng khi đưa vào tập train.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (collision/clearance check) khi spawn xe buýt theo lề đường để không xuyên cây hoặc leo vỉa hè; dịch người đi bộ sang vùng rìa xe buýt để có ca che khuất một phần thay vì lộ 100%.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Khung cảnh ngã tư rộng với đèn tín hiệu phía xa bên phải; xe buýt đỗ chắn ngang vạch vàng kép và cả phần giao lộ, ánh sáng tối đúng chất chập tối/đêm nhưng mưa rất khó nhận biết (chỉ thấy vài vệt mờ và mặt đường ẩm). Người đi bộ vẫn là cùng một model mặc đồ bảo hộ màu kaki đi ngay trước cửa lên xuống giữa thân xe buýt, hoàn toàn không bị che khuất; không có xe con nào xuất hiện trong khung hình (chỉ 2/7 actor nhìn thấy).
- Nhận xét nhãn: `bus #1` (`vis=0.987`, 569×240 px) và `person #3` (`vis=0.999`, 40×120 px) đều có mask và box sát khít, kể cả gương phải xe buýt, không sót đối tượng nào trong ảnh. Tuy nhiên toàn bộ nhãn đều ở trạng thái không bị che (visibility ~1.0), chưa phục vụ mục tiêu huấn luyện ca occlusion.
- Cần cải thiện kịch bản: Giữ góc rộng ngã tư nhưng đặt xe buýt vào làn dừng bên phải hướng dọc/chéo theo làn đường, bố trí thêm 1–2 xe con phía trước hoặc đang rẽ vào giao lộ, và thay đổi ngoại hình/tư thế người đi bộ.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đuôi xe buýt trèo lên vỉa hè bên trái ngay sát gốc cây, thân xe chắn ngang toàn bộ hai làn đường trước bức tường bê tông có đèn hắt sáng; người đi bộ (`person #3`) đứng ngay mép vỉa hè/bánh sau xe buýt. Điểm tích cực là có thêm một xe con màu đỏ (`car #16`) đang chạy trên nhánh đường bên phải phía xa, đúng yêu cầu có xe khác của S-01; tuy nhiên hạt mưa vẫn hầu như không thấy, chỉ có nền đường bóng ẩm.
- Nhận xét nhãn: Cả 3 vật thể nhìn thấy gồm `bus #1` (`vis=0.926`, bị tán cây che nhẹ góc trên trái), `person #3` (`vis=1.0`, 44×123 px) và `car #16` (`vis=1.0`, 129×39 px) đều có mask và box rất chuẩn, sát biên xe và người; không có vật nào thừa hoặc thiếu nhãn.
- Cần cải thiện kịch bản: Sửa vị trí spawn xe buýt lùi vào đúng lòng đường hoặc lề phải (tránh leo vỉa hè bên trái); tăng hiệu ứng hạt mưa/vệt nước văng bánh xe để camera dashcam nhận diện đặc trưng trời mưa thật hơn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt nằm rất gần camera (`713×316 px`), chắn ngang qua cả vạch vàng đôi và phần đầu chạm sát chậu hoa trên vỉa hè lát gạch bên phải, trông không tự nhiên về giao thông. Phía xa bên phải có một vật thể/ki-ốt hoặc xe buýt đỏ nhỏ cạnh tòa nhà nhưng quá mờ xa; ngoài ra dưới gầm xe buýt có lấp ló gầm một chiếc xe con ở phía sau. Mưa vẫn không thấy rõ, mặt đường có vết loang mờ kiểu texture lặp.
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=0.999`) gán sát vật. Tuy nhiên có nhãn nhiễu cực nặng: `car #4` dưới gầm xe buýt chỉ rộng 77 px, cao **5 px** (55 visible pixels, `vis=0.012`), mắt người gần như không nhận ra đó là ô tô. Nên **lọc bỏ** `car #4` vì box quá mảnh và visibility dưới ngưỡng (1.2%), giữ lại sẽ làm hỏng loss của detector.
- Cần cải thiện kịch bản: Áp dụng bộ lọc hậu kỳ `min_visible >= 0.15` và `min_area_px2` (ví dụ >= 400 px²) cho nhãn tự sinh; chỉnh vị trí camera lùi hoặc đặt xe buýt dọc làn để không che kín 74% chiều ngang khung hình và đâm sát bồn hoa.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt chắn ngang làn đường, bánh trước bên phải lấn sát lên mép vỉa hè/hàng rào ngôi nhà mái đỏ; ánh sáng tối, mặt đường ướt phản chiếu đèn pha yếu nhưng vẫn thiếu vệt mưa rơi và sương mù đặc trưng của S-01. Người đi bộ (`person #3`) tiếp tục lặp lại y hệt trang phục kaki và dáng đi giữa khung hình trước hông xe buýt; không thấy bất kỳ ô tô hay người đi bộ phụ nào khác.
- Nhận xét nhãn: Chỉ có `bus #1` (`vis=0.985`, 628×255 px) và `person #3` (`vis=1.0`, 44×138 px). Box và mask của cả hai đều chính xác, không sót nhãn đối tượng hiển thị, nhưng không có ca che khuất nào (visibility đều gần 1.0).
- Cần cải thiện kịch bản: Đa dạng hóa trang phục, giới tính, độ tuổi của người đi bộ (thay vì dùng mãi một model áo quần kaki) và bắt buộc spawn thêm 1 xe con phía trước hoặc ở làn đối diện trong góc FOV 90°.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt đỗ chắn ngang cả hai làn đường, đuôi xe chạm sát mép vỉa hè trái và đầu xe sát tòa nhà gạch đỏ bên phải. Khung hình có mật độ tốt hơn một số ảnh khác: có một xe con màu xanh đen (`car #12`) ở làn trái bên rìa ảnh và một xe con khác bị xe buýt che khuất gần hết chỉ thấy gầm và ánh đèn đỏ hắt xuống đường. Người đi bộ vẫn đi lộ hoàn toàn phía trước xe buýt; hạt mưa vẫn không thấy rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.986`), `person #3` (`vis=1.0`) và `car #12` (`vis=0.935`, bị cắt ở rìa trái khung hình, cần đánh dấu truncated) đều có mask/box sát vật. Riêng `car #7` dưới gầm xe buýt (`82×18 px`, `vis=0.183`, 885 px) chỉ lộ một phần cản dưới/lốp mờ — thuộc vùng ranh giới visibility thấp (18%), nên cân nhắc **lọc bỏ** hoặc đánh dấu `occluded` nghiêm ngặt vì không đủ đặc trưng nhận dạng xe con.
- Cần cải thiện kịch bản: Thay vì để `car #7` bị che lấp 82% dưới gầm xe buýt, nên cho xe buýt đỗ chếch góc 20–35° để xe phía sau hoặc người đi bộ ló ra tự nhiên ở phần đầu/đuôi xe; giữ và nhân rộng mật độ có 2–3 xe xuất hiện như frame này.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Sai hoàn toàn bối cảnh kịch bản S-01**: cảnh diễn ra bên trong đường hầm lát gạch trắng có đèn trần huỳnh quang sáng trưng (không có trời chập tối, không có mưa hay sương mù ngoài trời). Xe buýt đỗ ngang chắn gần kín chiều rộng hầm từ cột trụ bê tông bên trái đến sát tường gạch bên phải; người đi bộ đứng gần bánh sau trong vùng khá sáng. Ngoài ra dưới gầm đuôi xe buýt lộ một vệt xanh cực nhỏ của xe bị che.
- Nhận xét nhãn: `bus #1` (`vis=0.986`) và `person #3` (`vis=1.0`) sát vật. Nhãn `car #2` (`38×9 px`, 185 px, `vis=0.031`) chỉ là một dải pixel xanh rất mảnh dưới gầm đuôi xe buýt và bị chân người đi bộ cắt ngang — **phải lọc bỏ** vì không thể nhận biết là ô tô từ hình ảnh RGB.
- Cần cải thiện kịch bản: Loại bỏ các spawn point nằm trong đường hầm (underpass/tunnel) khỏi danh sách vị trí sinh kịch bản S-01 vì đường hầm triệt tiêu các tham số mặt trời −8° và mưa 42; bổ sung ngưỡng lọc visibility tối thiểu cho `car`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt quay ngang đường, đầu xe lao hẳn bánh trước lên vỉa hè sát mặt tiền tòa nhà trắng gắn nhiều cục nóng điều hòa; phần đuôi hướng ra ngã ba trống. Ánh sáng tối kiểu chập tối và mặt đường có vệt loang ướt nhưng thiếu hạt mưa rơi và hoàn toàn không có sương mù thấy được. Người đi bộ vẫn là cùng nhân vật kaki đi phía trước xe buýt, không có phương tiện khác trong khung hình.
- Nhận xét nhãn: `bus #1` (`vis=0.988`, 614×275 px) và `person #3` (`vis=1.0`, 43×133 px) đều bám sát biên, mask mịn, không bỏ sót đối tượng nào thấy được; tuy nhiên không có ca che khuất hoặc xe con phụ.
- Cần cải thiện kịch bản: Ràng buộc hướng xe buýt theo làn đường (`lane waypoint tangent`) thay vì quay vuông góc đâm lên vỉa hè; điều chỉnh hạt mưa trong CARLA (tăng `precipitation` hoặc bật hiệu ứng giọt nước/vệt mưa trên kính) và thêm xe khác tham gia giao thông.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Xe buýt đỗ chắn ngang đoạn đường cong, bánh trước bên phải leo ra ngoài vạch liền lên thảm cỏ lề đường trước ngôi nhà gỗ tối; bề mặt đường có các mảng bóng mờ kiểu hình vuông (texture artifact) dưới ánh đèn và bóng xe buýt hơi tách nhẹ ở gầm. Người đi bộ quen thuộc đi gần bánh sau phía trước xe buýt (`vis=1.0`), không có xe con hay người khác xung quanh (`tot=5` rất thưa).
- Nhận xét nhãn: `bus #1` (`vis=0.98`, 604×255 px) và `person #3` (`vis=1.0`, 45×129 px) có box và mask chính xác, không thiếu nhãn vật thể hiển thị.
- Cần cải thiện kịch bản: Không đặt kịch bản tại khúc cua hẹp làm xe buýt leo lên cỏ; tăng số lượng xe và người đi bộ ngẫu nhiên quanh khu vực camera (gần mức tối đa 40 xe, 20 người của S-01) để khung hình không quá trống trải.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt quay ngang đường, đầu xe lấn sát mép cỏ và gốc cây bên tường gạch phải; mặt đường ướt lộ rõ lỗi ô vuông lặp của texture phản chiếu (checkerboard tiling artifact) ở nửa dưới ảnh. Mưa rơi gần như không nhìn thấy, sương mù chỉ hơi mờ ở tòa nhà xa; người đi bộ vẫn cùng model áo kaki đi giữa đường trước xe buýt (`vis=1.0`), hoàn toàn không có xe nào khác (`tot=3`).
- Nhận xét nhãn: Hai nhãn `bus #1` (`vis=0.989`) và `person #3` (`vis=1.0`) khớp sát đối tượng; tuy nhiên kịch bản quá nghèo nàn về mật độ giao thông và không có ca che khuất.
- Cần cải thiện kịch bản: Giảm hiện tượng phản chiếu ô vuông bất thường của mặt đường CARLA (chỉnh `wetness` / roughness hợp lý); đặt thêm xe buýt ở làn đối diện hoặc xe con phía trước, đồng thời cho người đi bộ bước ra từ phía sau đầu/đuôi xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt đứng rất gần camera (`680×302 px`), chắn ngang hai làn có vạch vàng kép và đầu xe sát lề phải trước khu chung cư. Người đi bộ đi ngay sát bánh sau bên trái (`vis=1.0`), cùng một nhân vật lặp lại; dù metadata báo 36 actor trong bản đồ nhưng 34 actor đều khuất/ngoài tầm nhìn nên khung hình vẫn trống trơn chỉ có 1 xe buýt và 1 người. Mặt đường ẩm có vệt bóng vuông mờ, không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.978`) và `person #3` (`vis=1.0`, 52×146 px) có mask và bounding box sát vật, không sót nhãn đối tượng trong tầm mắt.
- Cần cải thiện kịch bản: Giữ khoảng cách camera–xe buýt ở mức 12–18 m để thấy rộng hơn bối cảnh giao lộ và các xe xung quanh; buộc hệ thống spawn xe nền (background traffic) ưu tiên nằm trong bán kính 50 m trước mặt ego vehicle thay vì rải đều toàn Town03.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt nằm ngang đường, đèn pha rọi trực tiếp vào bức tường chắn bê tông bên phải trông rất vô lý (như sắp đâm vào tường); mặt đường ướt có ánh đèn phản chiếu nhưng thiếu hạt mưa. Người đi bộ đi trước cửa xe buýt (`vis=1.0`). Phía sau đuôi xe buýt bên trái lấp ló mũi một xe con tối màu đang tiến tới (`car #17`) và dưới gầm đuôi có một vệt mảnh của xe khác (`car #2`).
- Nhận xét nhãn: `bus #1` (`vis=0.989`) và `person #3` (`vis=1.0`) chính xác. `car #17` (`23×29 px`, `vis=0.265`, 410 px) lộ phần mũi và đèn pha phía sau đuôi xe buýt là ca che khuất hợp lệ nên **giữ lại** (bật `occluded`); ngược lại `car #2` (`80×6 px`, `vis=0.028`, 144 px) chỉ là dải mảnh sát gầm xe buýt nên **lọc bỏ**.
- Cần cải thiện kịch bản: Tránh đặt xe buýt quay đầu vuông góc vào tường chắn bê tông; lọc bỏ nhãn có `visibility < 0.15` và chiều cao dưới ~12–15 px để loại bỏ các vệt gầm xe như `car #2`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh lặp lại gần giống ảnh 04 và 13 (đoạn đường cạnh bức tường chắn bê tông họa tiết khối). Đuôi xe buýt đè lên dải phân cách/vỉa hè bên trái sát cột đèn; bên phải có một xe con thể thao màu đỏ (`car #14`) chạy ra xa với ánh đèn hậu/pha mờ trên mặt đường ướt. Người đi bộ (`person #3`) vẫn mặc đồ kaki đi ngay trước hông xe buýt, hơi hở bóng nhẹ ở bàn chân, không bị che khuất; không thấy hạt mưa rơi.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.987`), `person #3` (`vis=1.0`) và `car #14` (`vis=0.968`, 181×59 px, bị cắt nhẹ rìa phải nên cần đánh dấu truncated) đều có mask và box bám sát vật thể, không có vật nào bị bỏ sót.
- Cần cải thiện kịch bản: Bố trí thêm các đoạn đường khác nhau thay vì lặp lại đoạn tường bê tông Town03; giữ những frame có xe phụ rõ ràng như `car #14` nhưng đặt xe buýt đúng làn để không leo lên dải phân cách trái.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lại trùng đúng vị trí tường chắn bê tông bên phải và dải phân cách nâng cao bên trái như các ảnh 04, 13, 14 (nền cảnh lặp lại nhiều). Bánh sau xe buýt trèo và lún nhẹ vào mép dải phân cách bên trái, đầu xe hướng sát tường; người đi bộ đứng/bước ngay sát đầu xe buýt bên phải (`vis=1.0`). Dù scene có 43 actor nhưng không có chiếc xe con nào xuất hiện trong khung hình; hạt mưa không thấy rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.981`) và `person #3` (`vis=0.999`, 38×122 px) gán box và mask chính xác; tuy nhiên phần lốp sau xe buýt hơi chìm vào vỉa hè trái làm mất chân lốp trong mask.
- Cần cải thiện kịch bản: Đa dạng hóa tọa độ spawn trên toàn bản đồ (hoặc dùng thêm Town05/Town10) để tránh lặp cảnh tường bê tông; kiểm tra chiều cao tiếp xúc bánh xe với lề đường và đảm bảo có xe con trong khung nhìn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khung hình phố dân cư tối, mặt đường ẩm phẳng; xe buýt đỗ chắn ngang cả 2 làn đường với đầu xe chạm mép vỉa hè phải. Điểm khác biệt hiếm hoi là có thêm một người đi bộ thứ hai (`person #7`, nữ mặc áo xanh quần đen) đứng trên vỉa hè cạnh ghế đá và thùng rác bên phải, nhưng tư thế đứng thẳng đơ hơi cứng; người đi bộ chính (`person #3`) bước qua trước bánh trước xe buýt. Không có xe con nào và không thấy hạt mưa.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`vis=0.978`), `person #3` (`vis=1.0`) và `person #7` (`vis=1.0`, 53×187 px) đều có mask và bounding box sát khít, phân tách tốt dù `person #3` đứng sát đầu xe buýt. Không sót nhãn.
- Cần cải thiện kịch bản: Cho `person #7` (hoặc thêm người đi bộ khác) tương tác với tình huống băng qua đường hoặc đứng chờ ngay sau đầu/đuôi xe buýt để tạo ca che khuất một phần, thay vì đứng tĩnh trên vỉa hè; thêm xe con ở làn bên.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt nằm ngang qua vạch vàng đôi giữa đường, đầu xe lấn qua vạch trắng sát hàng rào gạch bên phải; ánh sáng chập tối/đêm có đèn đường mờ xa nhưng thiếu mưa rơi rõ nét và mặt đường lộ ô vuông bóng loang nhẹ. Người đi bộ vẫn y nguyên model kaki bước ngang gần bánh sau phía trước xe buýt; chỉ có 3 actor toàn cảnh nên vắng tanh, không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.984`) và `person #3` (`vis=1.0`, 53×148 px) được gán nhãn chuẩn xác, mask khớp sát; không có lỗi sót hay thừa nhãn trên ảnh này.
- Cần cải thiện kịch bản: Đưa mật độ xe cộ trong vùng quan sát lên tối thiểu 2–4 xe; đặt camera chếch góc khác hoặc cho xe buýt chạy/đỗ theo chiều dọc đường để người đi bộ thực sự bước từ vùng khuất phía trước/sau xe buýt ra.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt nằm khá gần camera (`726×292 px`), chắn gần kín bề ngang con đường hẹp từ vỉa hè trái sang sát hàng rào gỗ trắng bên phải; phía sau là đường cầu vượt/tòa nhà chìm trong bóng tối và sương nhẹ. Người đi bộ đi giữa lòng đường ngay trước xe buýt, hoàn toàn không bị che; không thấy xe con nào lọt vào khung hình dù scene có 28 actor, và hạt mưa vẫn gần như vô hình.
- Nhận xét nhãn: `bus #1` (`vis=0.986`) và `person #3` (`vis=1.0`, 52×163 px) có box và mask rất sát, bao trọn cả gương phải của xe buýt; không bỏ sót đối tượng nào thấy được trong ảnh.
- Cần cải thiện kịch bản: Trên đường 2 làn hẹp, không nên đặt xe buýt dài nằm ngang chắn hết đường (phi thực tế); cho người đi bộ xuất hiện từ phía đầu/đuôi xe buýt để đúng mục tiêu "khuất tầm nhìn" của S-01.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có hai dàn đèn giao thông bật đỏ; xe buýt đỗ chắn ngang vạch dừng giữa giao lộ, mặt đường ẩm hơi phản chiếu ánh đèn nhưng gần như không thấy mưa hay sương mù. Người đi bộ đi ngang trước phần giữa xe buýt (`vis=1.0`); bối cảnh ngã tư trống trải, không thấy ô tô hay người nào khác ngoài 2 vật thể chính (`tot=6`).
- Nhận xét nhãn: `bus #1` (`vis=0.988`, 582×237 px) và `person #3` (`vis=1.0`, 27×126 px) có box và mask chính xác, ôm gọn dáng người đang bước chân; không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm vạch kẻ người đi bộ (zebra crossing) tại vị trí băng qua và thêm các xe đang dừng đèn đỏ ở các hướng của ngã tư để tăng tính chân thực của kịch bản giao lộ đêm mưa.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh dưới gầm cầu vượt/đường sắt trên cao với các thanh dầm thép phía trên. Xe buýt nằm ngang đường, đầu xe chạm sát/đè nhẹ vào trụ bê tông lớn trên vỉa hè bên phải (`lỗi vị trí/suýt va chạm trụ cầu`), bóng gầm hơi tách đường và mặt đường lộ ô vuông phản chiếu. Người đi bộ vẫn mặc đồng phục kaki bước gần bánh trước xe buýt (`vis=1.0`); không có xe con nào xuất hiện trong khung hình.
- Nhận xét nhãn: `bus #1` (`vis=0.986`, 594×258 px) và `person #3` (`vis=1.0`, 41×128 px) có mask và box bám sát biên vật thể (góc đầu xe tách rõ khỏi trụ bê tông phía sau); không có lỗi nhãn.
- Cần cải thiện kịch bản: Tránh spawn xe buýt ngay sát trụ cầu vượt bên vỉa hè; giữ bối cảnh dưới cầu vượt làm biến thể ánh sáng phức tạp nhưng cần thêm xe đi ngược chiều và hiệu ứng mưa ở vùng ngoài gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Bối cảnh ngã tư cạnh cầu vượt thép phía sau; xe buýt nằm ngang đường, đèn giao thông phía trên bật đỏ. Phía sau đuôi xe buýt bên trái có một xe con màu xanh đậm (`car #4`) bật đèn pha đang chạy tới và bị đuôi xe buýt che mất nửa sau — đây là một ca che khuất xe khá tự nhiên; người đi bộ (`person #3`) bước trước đuôi xe buýt nhưng vẫn lộ 100%. Hạt mưa vẫn hầu như không thấy rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.985`), `person #3` (`vis=1.0`) và `car #4` (`vis=0.58`, 129×77 px) có mask và box rất chuẩn, nên **giữ** `car #4` làm mẫu che khuất một nửa. Tuy nhiên xuất hiện nhãn rác `car #2` kích thước chỉ **6×2 px** (9 visible pixels, `vis=0.001`) dính ngay sát lốp sau bên phải người đi bộ — **bắt buộc phải lọc bỏ**.
- Cần cải thiện kịch bản: Thiết lập ngưỡng lọc cứng `min_area_px2 >= 100–400` và `min_visible >= 0.15` để loại các box 6×2 px như `car #2`; tiếp tục tận dụng cách bố trí xe bị che một nửa như `car #4` nhưng áp dụng tương tự cho người đi bộ.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: **Lỗi bối cảnh và va chạm kép**: xe buýt lại bị spawn bên trong đường hầm đèn huỳnh quang sáng (sai hoàn toàn điều kiện chập tối/đêm mưa của S-01), đồng thời phần đuôi xe buýt **đâm xuyên/lún vào cột trụ bê tông lớn bên trái**. Người đi bộ đi phía trước bánh trước xe buýt, ánh sáng trong hầm sáng hơn ngoài trời nhưng vẫn thiếu tính thực tế do xe buýt chắn ngang hầm một chiều.
- Nhận xét nhãn: `bus #1` bị trụ hầm che mất đuôi nên `vis=0.862`, mask cắt đúng theo mép cột trụ và box bao phần nhìn thấy; `person #3` (`vis=1.0`) sát vật. Dù mask cắt chuẩn, cả frame bị hỏng vật lý (xe xuyên cột hầm) và sai thời tiết nên cần loại khỏi tập train.
- Cần cải thiện kịch bản: Chặn hoàn toàn vùng tunnel khi chọn vị trí spawn cho kịch bản mưa đêm; kiểm tra bounding volume 3D của xe buýt so với trụ/tường trước khi chụp frame.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới gầm cầu vượt dầm vàng, bối cảnh lặp lại gần giống ảnh 20 (`a126bc19.png`). Xe buýt nằm ngang chiếm hết mặt đường, bánh trước trèo nhẹ lên mép vỉa hè bên phải sát mặt kính cửa hàng; người đi bộ vẫn mặc bộ kaki đứng/bước giữa lòng đường trước xe buýt (`vis=1.0`). Không thấy xe con hay người khác (`tot=3`), mặt đường bóng nhẹ nhưng không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.984`, 683×282 px) và `person #3` (`vis=1.0`, 49×153 px) có box và mask sát khít, không bỏ sót đối tượng nào hiển thị.
- Cần cải thiện kịch bản: Giảm số frame đặt dưới cầu vượt giống nhau; bố trí xe con chạy ở làn bên hoặc phía trước theo đúng mô tả S-01 ("một xe con phía trước") và cho người đi bộ bước ra từ đầu xe đang khuất.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Frame lỗi nghiêm trọng nhất cả lô**: trong đường hầm cong sáng đèn trần (không có mưa/trời tối ngoài trời), một cột trụ bê tông to ở giữa hầm **đâm xuyên cắt đôi thân xe buýt** thành hai mảnh tách rời nhau! Người đi bộ (`person #3`) đứng ngay vùng bóng tối sát chân cột trụ nên rất tối và mờ vào nền cột, trông hoàn toàn phi vật lý.
- Nhận xét nhãn: `bus #1` (`vis=0.66`) bị cắt làm đôi bởi cột trụ nhưng lại dùng **một bounding box duy nhất** bao trùm cả cột trụ bê tông ở giữa (khá nhiễu cho bài toán detection); `person #3` (`vis=1.0`) box sát người dù tương phản rất kém. Frame này cần **loại bỏ hoàn toàn**.
- Cần cải thiện kịch bản: Cấm spawn trong hầm ngầm và thêm bước kiểm tra giao cắt tĩnh (static mesh overlap check) để loại bỏ ngay khi có vật cản cắt giữa xe buýt.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Một trong số ít frame có **vạch đi bộ qua đường** rõ ràng và ánh sáng tối ban đêm hợp lý; mặt đường ướt phản chiếu đèn pha của chiếc xe con đỏ (`car #6`) đang đi từ phía sau đầu xe buýt sang phải. Người đi bộ đi ngay trên vạch qua đường phía trước xe buýt (`vis=1.0`); tuy nhiên mưa rơi vẫn rất mờ nhạt khó thấy trên nền trời tối.
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.0`) và `car #6` (`vis=0.457`, 57×36 px bị đầu xe buýt che một nửa) đều được gán chuẩn xác và rất giá trị cho huấn luyện. Riêng `car #2` cạnh bánh sau xe buýt chỉ có kích thước **3×3 px** (7 pixel, `vis=0.002`) — điểm nhiễu không thể nhận diện, cần **lọc bỏ**.
- Cần cải thiện kịch bản: Ưu tiên chọn các ngã tư có vạch qua đường như frame này; thêm rule lọc bỏ box dưới 20×20 px hoặc `vis < 0.15` để tự động xóa `car #2`, đồng thời cho thêm một người đi bộ ló ra sau đầu xe buýt.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Tiếp tục lặp lại bối cảnh dưới gầm cầu vượt thép (tương tự ảnh 20 và 23); xe buýt quay ngang giữa đường, đầu xe sát lề phải và cột đèn, mặt đường có vết ô vuông lặp khi phản chiếu ánh sáng. Người đi bộ vẫn cùng model áo kaki đi trước thân xe buýt (`vis=1.0`). Phía xa tít dưới gầm cầu bên trái có một chấm xanh rất nhỏ của xe con (`car #4`).
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=1.0`) sát vật. Riêng `car #4` ở xa (`9×4 px`, 27 pixel, `vis=1.0`) quá nhỏ, chỉ là một chấm mờ chưa tới 10 px bề ngang — **nên lọc bỏ** vì nhỏ hơn ngưỡng tối thiểu (~20×20 px), giữ lại dễ khiến model học nhầm nhiễu ở xa.
- Cần cải thiện kịch bản: Áp dụng ngưỡng diện tích tối thiểu theo độ phân giải ảnh để loại xe quá xa như `car #4`; giảm tỷ lệ frame dưới cầu vượt để cảnh đường phố đa dạng hơn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: **Lỗi va chạm nặng tại lối vào hầm/dốc tường**: toàn bộ khoảng 20% phần đuôi xe buýt bị **chôn chìm vào bức tường bê tông tối màu bên trái**, đèn pha rọi mạnh vào tường bên phải tạo tương phản gắt. Người đi bộ đứng ngay vùng tối sát vách tường và đuôi xe buýt (`person #3`) khiến phần thân trên bị chìm vào nền tối khó nhìn; không có xe khác và không thấy mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.797`) bị tường cắt cụt phần đuôi, mask và box ôm phần lòi ra ngoài; `person #3` (`vis=1.0`) mask bám sát dù vùng ảnh rất tối. Tuy nhiên do xe buýt xuyên tường phi vật lý nên frame này cần loại bỏ.
- Cần cải thiện kịch bản: Loại bỏ các đoạn dốc hầm/tường hẹp khỏi vùng spawn xe buýt; tăng nguồn sáng phụ (đèn đường hoặc đèn pha xe ego) vừa phải để người đi bộ vùng tối vẫn phân biệt được đường nét hợp lý.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Giao lộ phố có tòa nhà cao tầng bên phải và ki-ốt nhỏ bên trái; xe buýt đỗ chắn ngang đường, phần đầu sát mép vỉa hè phải. Có 2 người đi bộ: `person #3` (model kaki lặp lại) bước gần đầu xe buýt và `person #29` (nam mặc áo caro, quần tối màu) đứng quay lưng trên vỉa hè bên phải. Dù scene có 38 actor nhưng không thấy ô tô nào khác lọt vào khung hình; mưa rơi vẫn không thấy rõ trên ảnh.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`vis=0.98`), `person #3` (`vis=1.0`) và `person #29` (`vis=0.999`, 40×92 px) đều có mask và box chuẩn xác, phân tách rõ ràng và đủ kích thước để giữ huấn luyện.
- Cần cải thiện kịch bản: Cho người đi bộ phụ như `person #29` di chuyển qua đường hoặc đứng phía sau đầu/đuôi xe buýt để tạo ca che khuất một phần thay vì đứng bất động trên vỉa hè; bổ sung xe con chạy gần giao lộ.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư rộng có đèn giao thông xanh ở bên trái và đỏ phía sau nóc xe buýt; xe buýt đỗ chắn ngang đường với bánh trước lấn lên mép vỉa hè cạnh cột đèn trắng bên phải. Ánh sáng hơi tối kèm mặt đường ẩm phản chiếu nhưng vẫn thiếu vệt mưa rơi và sương mù. Người đi bộ quen thuộc đi giữa lòng đường trước hông xe buýt (`vis=1.0`); không có xe con nào xuất hiện trong cảnh.
- Nhận xét nhãn: `bus #1` (`vis=0.982`, 598×245 px) và `person #3` (`vis=1.0`, 40×131 px) có box và mask bám sát vật thể, không bỏ sót nhãn nào trong khung hình.
- Cần cải thiện kịch bản: Đưa xe buýt về đúng làn đường (không leo vỉa hè cột đèn), bổ sung 1–2 xe con dừng chờ hoặc chạy cắt ngang giao lộ và tăng độ hiển thị của mưa/nước bắn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Nền cảnh trùng lặp hoàn toàn với ảnh 13 (`659549ba.png`): xe buýt nằm ngang rọi đèn pha thẳng vào tường chắn bê tông bên phải, bánh sau sát dải phân cách bên trái. Người đi bộ mặc đồ kaki bước qua trước đầu xe buýt (`vis=1.0`); dưới gầm đuôi xe buýt lộ một mảng nhỏ lốp và cản của một chiếc xe con bị che gần hết (`car #2`). Không thấy xe nào khác dù `tot=37`, hạt mưa vẫn vô hình.
- Nhận xét nhãn: `bus #1` (`vis=0.985`) và `person #3` (`vis=1.0`) có nhãn chuẩn xác. Nhãn `car #2` (`81×11 px`, 428 px, `vis=0.094`) chỉ lộ phần gầm và mép lốp dưới gầm xe buýt — visibility dưới 10%, rất khó nhận dạng đặc trưng xe con nên **nên lọc bỏ** để tránh nhiễu false positive.
- Cần cải thiện kịch bản: Xóa hoặc thay đổi tọa độ sinh để tránh lặp lại đúng góc tường bê tông này; đặt giới hạn lọc nhãn `min_visible >= 0.15` cho lớp `car` và dịch người đi bộ sang phía sau đầu xe buýt để tạo đúng tình huống khuất tầm nhìn.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Đặt xe buýt và người đi bộ sai bản chất tình huống che khuất & gây lỗi va chạm vật lý:** Trong cả 30/30 ảnh, xe buýt `Mitsubishi Fuso Rosa` luôn bị đặt xoay ngang 90° chắn giữa đường (nhiều frame leo vỉa hè, đâm xuyên cây ở ảnh 02, đâm cột/tường hầm ở ảnh 22, 24, 27), còn người đi bộ chính (`person #3`) luôn dùng duy nhất một model áo quần kaki và luôn đi **hoàn toàn lộ thiên phía trước xe buýt** (`vis >= 0.999`, hiển thị `vis=1.00` ở 30/30 ảnh), không có ca nào thực sự bước ra từ điểm mù sau xe buýt như mục tiêu của S-01.
  2. **Nhãn tự sinh giữ lại quá nhiều box siêu nhỏ / bị che gần hết ở gầm xe:** Tuy mask và box bám sát pixel hiển thị, bộ sinh nhãn không lọc ngưỡng diện tích và visibility nên xuất hiện nhiều box rác gây nhiễu cho huấn luyện (như `car #2` chỉ 6×2 px `vis=0.001` ở ảnh 21, 3×3 px `vis=0.002` ở ảnh 25, dải gầm xe cao 5–11 px ở ảnh 05, 08, 13, 30, hoặc `car #4` 9×4 px ở ảnh 26).
  3. **Thời tiết mưa và mật độ giao thông không đạt S-01, cảnh nền lặp lại:** Dù cấu hình ghi mưa 42, sương 12, tối đa 40 xe và 20 người, ảnh thực tế hầu như không thấy hạt mưa rơi (chủ yếu thấy mặt đường ẩm kèm lỗi ô vuông phản chiếu) và 4/30 ảnh rơi vào đường hầm kín sáng đèn trần (08, 22, 24, 27); phần lớn khung hình trống trơn không thấy xe con hay người phụ nào (21/30 ảnh không có thân xe con rõ ràng); bối cảnh chỉ quanh quẩn Town03 với góc tường bê tông và gầm cầu vượt lặp đi lặp lại.
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là trẻ em, người mặc áo mưa/áo tối màu) bước ra đột ngột từ sau hoặc trước đầu xe buýt đang đỗ/chạy dọc làn (bị che 30–70%, `0.3 <= vis <= 0.7`).
  - Bối cảnh giao thông Việt Nam thực tế: ngõ hẹp, vỉa hè nhiều xe đỗ, giờ tan tầm đông đúc nhiều xe buýt/ô tô/người đi xe hai bánh, người đi bộ băng qua đường đêm mưa có vệt mưa và ánh đèn lóa mặt đường, và tình huống sương mù dày hoặc ngược sáng.
  - Đa dạng loại xe buýt, góc nhìn (xe buýt đỗ chéo hoặc song song làn đường thay vì chỉ vuông góc 90°) và đa dạng nhân vật (ngoại hình, trang phục, chiều cao, tư thế).
- Đề xuất kịch bản cho lần chạy sau:
  - **Hình học & Va chạm:** Đặt xe buýt theo tiếp tuyến làn đường (`lane waypoint`) ở lề phải hoặc làn dừng đỗ (góc lệch 0–25° so với hướng camera ego), chạy kiểm tra va chạm 3D trước khi render và **cấm spawn trong đường hầm/gầm cầu kín**.
  - **Người đi bộ & Độ che khuất:** Tăng đa dạng asset người đi bộ (ít nhất 10–15 model khác nhau về trang phục, chiều cao) và thiết lập trigger để người đi bộ di chuyển từ phía bị xe buýt che khuất (`vis ~ 0.3–0.7`) bước vào làn xe ego, kết hợp ghi chuỗi frame liên tiếp (trước–trong–sau khi ló ra).
  - **Mật độ & Thời tiết:** Spawn xe nền tập trung trong bán kính 60 m phía trước camera để luôn có 2–5 xe con trong khung hình; tăng cường hiệu ứng hạt mưa/giọt nước trên camera và điều chỉnh độ nhám mặt đường để loại bỏ texture ô vuông giả tạo; đồng thời bật hậu kỳ lọc bỏ nhãn có `box_area < 400 px²` (hoặc cạnh < 12 px) và `visibility < 0.15`.
