# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh đường rộng nhiều làn trước tòa nhà gạch đỏ bên trái, trời tối đúng chập tối nhưng không thấy hạt mưa rơi hay sương mù, chỉ có mặt đường ẩm phản chiếu ánh sáng. Xe buýt nằm chắn ngang 90° qua vạch vàng đôi giữa đường, phần bánh trước trông hơi lơ lửng thiếu bóng tiếp xúc; giao thông trống trơn (chỉ có 1 xe buýt và 1 người đi bộ, thấp hơn nhiều so với mật độ yêu cầu 40 xe / 20 người). Người đi bộ đi ngay phía trước thân xe buýt, không bị che khuất.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, 42×128 px) có mask và box ôm sát vật thể, đúng lớp, không sót vật thể nào trong khung hình; có 14 đối tượng ẩn (`vis=0`) không vẽ box là hợp lý.
- Cần cải thiện kịch bản: Sửa vị trí đặt xe buýt (đỗ dọc lề hoặc rẽ theo góc hợp lý thay vì chắn ngang vạch vàng đôi), thêm xe/người trong tầm nhìn camera và tăng mật độ mưa (`precipitation` 60–80) để thấy rõ trời mưa.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường hẹp có tường đá chắn bên phải và dải phân cách trồng cây bên trái. Lỗi mô phỏng nặng: phần đuôi xe buýt leo lên dải phân cách và bị thân cây xanh đâm xuyên trực tiếp qua thân xe. Người đi bộ đi phía trước bánh trước xe buýt, mặt đường bóng ướt nhưng không thấy hạt mưa, không thấy xe cộ nào khác dù có tới 39 đối tượng bị che/ngoài khung hình.
- Nhận xét nhãn: `bus #1` (`vis=0.94`) bị tán lá và thân cây che một phần phía trên bên trái, mask tách đúng vùng tán cây nhưng tổng thể đối tượng bị lỗi vật lý (xuyên cây) nên ảnh này không tốt để huấn luyện; `person #3` (`vis=1.00`, 48×145 px) box và mask rất sát.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (collision check) khi spawn xe buýt để không đâm xuyên cây/dải phân cách, đồng thời loại bỏ các vị trí đường quá hẹp không đủ chỗ đặt xe buýt chắn ngang.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Khu vực ngã tư có cột đèn đường và đèn giao thông (đèn đỏ bên phải). Xe buýt nằm chắn ngang giữa giao lộ đè lên vạch vàng đôi, người đi bộ băng ngang ngay phía trước giữa thân xe buýt (cùng 1 model người như ảnh 01, 02). Không thấy hạt mưa hay sương mù, giao thông quanh ngã tư hoàn toàn vắng vẻ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, 40×120 px) đều có box và mask chính xác, sát biên vật thể, không có nhãn nhiễu hay vật thể bị sót.
- Cần cải thiện kịch bản: Bổ sung thêm xe dừng chờ đèn đỏ hoặc xe di chuyển ở các hướng giao lộ cho đúng mật độ S-01, và cho người đi bộ xuất hiện ở nhiều vị trí che khuất hơn (mới ló ra từ đầu/đuôi xe buýt).

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cùng đoạn đường có tường đá bên phải và dải phân cách bên trái như ảnh 02. Đuôi xe buýt vẫn leo lên dải phân cách ngay sát gốc cây, tán cây hơi che góc trên trái xe buýt. Có thêm 1 xe con chạy ở làn bên phải giúp khung cảnh đỡ trống hơn, nhưng người đi bộ vẫn hoàn toàn lộ diện phía trước bánh sau xe buýt và trời vẫn không thấy mưa rơi.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.93`), `person #3` (`vis=1.00`, 44×123 px) và `car #16` (`vis=1.00`, 129×39 px) đều có box và mask sát vật thể, rõ ràng, nên giữ đầy đủ cả 3 nhãn.
- Cần cải thiện kịch bản: Giảm tần suất lấy mẫu lặp lại trên cùng đoạn đường tường đá, kiểm tra lại vị trí spawn để đuôi xe buýt không tràn lên dải phân cách và đổi đa dạng mẫu người đi bộ.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường phố gần quảng trường có các bồn hoa lát gạch bên phải. Xe buýt ở rất gần camera (chiếm phần lớn khung hình), bánh trước bị lún/cắt vào mép vỉa hè bên phải sát bồn hoa. Mặt đường phản chiếu nhẹ nhưng không có hạt mưa, người đi bộ vẫn ở phía trước thân xe.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, 46×156 px) bám sát vật thể. Tuy nhiên `car #4` (`bbox=[444, 295, 77, 5]`, `px=55`, `vis=0.012`) chỉ là một dải mảnh cao 5 px lộ ra dưới gầm xe buýt, mắt thường gần như không thể nhận ra là ô tô — cần lọc bỏ nhãn này vì gây nhiễu cho mô hình 2D.
- Cần cải thiện kịch bản: Lọc bỏ tự động các nhãn có `visibility < 0.15` hoặc chiều cao/rộng `< 15–20 px`, giữ khoảng cách xe buýt 10–12 m đúng S-01 để tránh xe quá sát và lấn lên vỉa hè.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong khu dân cư với tường chắn bên trái và nhà dân có hàng rào bên phải. Xe buýt chắn ngang sát mép vỉa hè phải, người đi bộ đi trước phần đầu xe buýt. Ánh sáng chập tối hợp lý nhưng không có mưa rơi hay sương mù, đường hoàn toàn vắng xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, 44×138 px) có mask và box khớp chặt với vật thể, không bị sót nhãn.
- Cần cải thiện kịch bản: Thêm phương tiện ở làn ngược chiều hoặc phía sau xe buýt, tăng hiệu ứng mưa/sương và thay đổi tư thế/trang phục người đi bộ (hiện vẫn giống hệt các ảnh trước).

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường nhiều làn rộng có dải phân cách bên trái và tòa nhà gạch đỏ bên phải. Có thêm xe con màu tối đang chạy ở làn đối diện bên trái và một xe con khác bị khuất gần hết phía sau xe buýt (chỉ thấy ánh đèn phanh đỏ phản chiếu dưới gầm). Đuôi xe buýt hơi nhô qua dải phân cách, trời không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, bị cắt một phần mép trái ảnh) đều có box và mask tốt, nên giữ. Riêng `car #7` (`bbox=[428, 283, 82, 18]`, `px=885`, `vis=0.183`) chỉ lộ phần gầm/cản thấp 18 px dưới gầm xe buýt, rất khó nhận diện đặc trưng ô tô — nên cân nhắc lọc bỏ hoặc đánh dấu `ignore/occluded`.
- Cần cải thiện kịch bản: Giữ mật độ có nhiều xe như ảnh này nhưng đặt xe phía sau lệch sang một bên xe buýt (thay vì bị che gần hết dưới gầm) để tạo mẫu che khuất một phần hữu ích (`vis` khoảng 0.3–0.6).

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh nằm hoàn toàn **bên trong hầm chui** (trần bê tông, đèn tuýp, tường gạch trắng bên phải, cột bê tông bên trái). Sai kịch bản S-01 nặng: xe buýt chắn ngang hết bề rộng đường hầm và người đi bộ băng qua trong hầm là tình huống phi thực tế; ngoài ra trong hầm có mái che nhưng mặt đường lại ướt sũng bóng loáng bất hợp lý.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát vật thể. Tuy nhiên `car #2` (`bbox=[240, 286, 38, 9]`, `px=185`, `vis=0.031`) chỉ là vệt nhỏ 9 px dưới gầm đuôi xe buýt — nhãn nhiễu rõ rệt, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Loại bỏ các waypoint trong hầm chui khỏi danh sách sinh kịch bản đêm mưa S-01 và thêm bộ lọc loại box có `vis < 0.15`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố đô thị cạnh tòa nhà trắng có nhiều cục nóng điều hòa bên phải. Xe buýt đặt chắn ngang đường với bánh trước sát/chồm lên mép vỉa hè bên phải; người đi bộ đi ngang phía trước đầu xe. Đường hơi ẩm nhưng không thấy mưa rơi, không có xe hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, 43×133 px) có box và mask khớp chính xác, không có đối tượng thừa hay thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mật độ giao thông xung quanh, cho xe buýt đậu song song sát lề tòa nhà thay vì quay ngang đường, và thêm hiệu ứng mưa/vệt nước rõ ràng hơn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu ngoại ô/dân cư có bãi cỏ và nhà gỗ hai bên. Bánh trước xe buýt lao lên lề cỏ bên phải, thân xe chắn ngang khúc cua. Không thấy mưa hay sương mù, mặt đường khá khô, vắng hoàn toàn phương tiện khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, 45×129 px) được gán nhãn sát vật thể, không bị lệch hay sót.
- Cần cải thiện kịch bản: Kiểm tra giới hạn làn đường (road boundary) để bánh xe buýt không leo lên lề cỏ, đồng thời bổ sung thêm xe chạy trên đường và tăng tham số mưa/vũng nước.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng chạy dọc tường gạch và hàng cây thưa bên phải. Bề mặt đường lộ rõ các mảng phản chiếu hình ô vuông/lát gạch trông rất giả (lỗi texture mặt đường ướt của đồ họa). Xe buýt chắn ngang làn, người đi bộ ở giữa đường phía trước xe, không thấy hạt mưa và không có xe cộ khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, 38×115 px) chính xác, gọn gàng, không có nhãn nhiễu.
- Cần cải thiện kịch bản: Tăng mật độ xe/người, điều chỉnh chất lượng vật liệu mặt đường ướt hoặc tăng lượng nước đọng (`wetness`/`puddles`) để giảm hiệu ứng ô vuông giả, và thay đổi góc xoay xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố đô thị cạnh khu chung cư có ban công bên phải. Xe buýt ở gần camera hơn mức 10–12 m (chiếm tới 680×302 px), nằm chắn ngang vạch vàng đôi. Người đi bộ đi ngay trước bánh sau xe buýt; dù trong scene có 34 đối tượng ẩn nhưng khung hình thực tế hoàn toàn vắng bóng xe khác, không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, 52×146 px) có box và mask ôm sát đối tượng, không có lỗi nhãn.
- Cần cải thiện kịch bản: Giữ khoảng cách camera–xe buýt đa dạng hơn (10–25 m), thêm người đi bộ trên vỉa hè khu chung cư và đặt thêm xe ở phía trước/bên cạnh để không bị xe buýt che khuất toàn bộ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đoạn đường có tường đá chắn bên phải (giống ảnh 02, 04). Đầu xe buýt cắm sát vào tường đá, đèn pha chiếu thẳng vào tường trông rất vô lý; đuôi xe nhô sang dải phân cách trái. Người đi bộ ở giữa làn phía trước xe, không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn xác. Tuy nhiên có 2 xe con bị che nặng: `car #2` (`bbox=[256, 284, 80, 6]`, `px=144`, `vis=0.028`) chỉ là vệt 6 px dưới gầm đuôi xe buýt — cần lọc bỏ; `car #17` (`bbox=[222, 235, 23, 29]`, `px=410`, `vis=0.265`) lộ một góc nhỏ sau đuôi xe buýt bên trái, có thể giữ làm ca che khuất khó (gắn cờ `occluded`) nhưng kích thước khá nhỏ.
- Cần cải thiện kịch bản: Không đặt xe buýt vuông góc đối mặt trực tiếp với tường chắn, giảm lặp lại vị trí này và lọc bỏ nhãn có `vis < 0.15`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Gần như trùng lặp hoàn toàn bối cảnh và góc chụp với ảnh 04 (cùng đoạn tường đá phải, cùng cột đèn trên dải phân cách trái, thậm chí có xe con chạy ở đúng vị trí làn phải). Khác biệt duy nhất là vị trí người đi bộ dịch sang phải một chút. Vẫn thiếu hạt mưa và sương mù rõ rệt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`, 181×59 px, cắt nhẹ ở mép phải) đều có mask và box rất sát, chất lượng nhãn tốt.
- Cần cải thiện kịch bản: Tăng bước nhảy không gian/vị trí spawn giữa các frame hoặc dùng nhiều bản đồ (Town01, Town05, Town10HD) để tránh sinh ra nhiều ảnh gần như trùng hệt nhau.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đúng đoạn đường tường đá như ảnh 02, 04, 13, 14. Đuôi xe buýt leo lên dải phân cách bên trái và **chạm/lồng vào cột đèn đường** (thấy chân cột đèn ló ra ngay dưới gầm đuôi xe buýt). Người đi bộ đi ngay trước bánh trước, không thấy xe nào khác dù có 41 đối tượng ẩn.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, 38×122 px) có box và mask sát biên; không sót nhãn nhưng lỗi va chạm với cột đèn làm giảm tính chân thực của ảnh.
- Cần cải thiện kịch bản: Kiểm tra va chạm với cột đèn và lề dải phân cách trước khi chụp, đồng thời loại bỏ trùng lặp vị trí trên đoạn đường này.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường khu dân cư hẹp 2 làn có ghế đá, hàng rào cây và thùng rác trên vỉa hè phải. Điểm cộng: đây là một trong rất ít ảnh có **người đi bộ thứ hai** (`person #7`, nữ mặc áo tối màu) đứng trên vỉa hè ngay sát đầu xe buýt. Tuy nhiên xe buýt chắn kín cả 2 làn từ vỉa hè trái sang vỉa hè phải, và vẫn không thấy mưa rơi.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`, 48×145 px) và `person #7` (`vis=1.00`, 53×187 px) đều có box và mask rất chính xác, tách biệt rõ ràng dù đứng gần gương xe buýt.
- Cần cải thiện kịch bản: Giữ ưu điểm có nhiều người đi bộ đa dạng trang phục/giới tính như ảnh này, nhưng đặt xe buýt đỗ song song làn phải để người đi bộ ló ra từ sau xe một cách tự nhiên.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng sát tường gạch bên phải, xa bên trái có cầu vượt. Xe buýt ở khá gần camera, chắn ngang vạch vàng đôi; người đi bộ bước qua trước bánh sau (quay mặt sang trái). Mặt đường lộ rõ ô vuông phản chiếu giả, không thấy mưa rơi và vắng hoàn toàn xe khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, 53×148 px) có box và mask ôm sát đối tượng, không lỗi nhãn.
- Cần cải thiện kịch bản: Tăng mật độ xe/người lưu thông, điều chỉnh ánh sáng/mưa cho giống đêm mưa thật hơn và cho người đi bộ bị xe buýt che một phần ở một số frame.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có dải phân cách bên trái và hàng rào gỗ trắng + cây xanh bên phải. Xe buýt quá gần camera (`726×292 px`, chắn kín toàn bộ bề rộng lòng đường từ dải phân cách đến lề phải), gây cảm giác bố cục chật chội và che sạch 26 đối tượng phía sau. Không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, 52×163 px) có box và mask rất sát, sạch sẽ, không sót vật thể.
- Cần cải thiện kịch bản: Đưa khoảng cách xe buýt ra xa hơn (đúng 10–15 m hoặc đa dạng hóa khoảng cách), xoay góc xe buýt để không che kín hoàn toàn hậu cảnh.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư lớn với các tòa nhà gạch có đèn cửa sổ sáng và hệ thống đèn giao thông đỏ ở hai bên. Xe buýt nằm ngang ngay trên vạch dừng ngã tư, người đi bộ ở chính giữa phía trước xe (góc nghiêng hẹp). Ánh sáng đô thị ban đêm trông khá ổn nhưng vẫn thiếu hạt mưa và hoàn toàn không có xe khác dừng đèn đỏ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, 27×126 px) bám sát vật thể, không có nhãn lỗi hay bỏ sót.
- Cần cải thiện kịch bản: Bổ sung xe cộ dừng chờ đèn đỏ ở các làn bên cạnh/ngược chiều và thêm người đi bộ qua đường trên vạch kẻ ngã tư để đúng bối cảnh giao lộ đô thị.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường bên dưới gầm cầu vượt/đường sắt trên cao. Phần gương chiếu hậu và đầu xe buýt sát/chồng lấn ngay vào trụ cầu bê tông lớn bên vỉa hè phải. Mặt đường bóng ướt dưới gầm cầu nhưng không thấy mưa, không có phương tiện nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, 41×128 px) có box và mask khớp chính xác; phần gương xe buýt sát trụ cầu vẫn được tách đúng.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách an toàn với trụ cầu khi đặt xe buýt, tăng mật độ giao thông và thêm cảnh ngoài trời có mưa rõ ràng hơn thay vì chụp dưới gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư gần cầu vượt với đèn giao thông đỏ bên phải. Có thêm xe con màu xanh/tối bật đèn pha ở làn đối diện bên trái đang bị đuôi xe buýt che một phần — tình huống giao thông thực tế hơn hẳn các ảnh trống. Tuy nhiên người đi bộ vẫn lộ 100% trước xe buýt và trời không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, 129×77 px, che khuất một phần rất tốt để train) đều chuẩn xác. Riêng `car #2` (`bbox=[307, 294, 6, 2]`, `px=9`, `vis=0.001`) chỉ là một chấm 6×2 px cạnh bánh sau xe buýt — nhãn nhiễu nặng, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc hậu kỳ (`vis >= 0.15` và diện tích `>= 20×20 px`) để loại bỏ triệt để các chấm nhiễu như `car #2`, đồng thời tạo thêm ca người đi bộ bị che khuất một phần tương tự `car #4`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Tiếp tục bối cảnh **bên trong hầm chui** (tương tự ảnh 08). Trụ bê tông lớn bên trái che khuất một phần đuôi xe buýt (và phần đuôi xe gần như chạm sát/cắm vào trụ). Xe buýt chắn ngang đường hầm cùng người đi bộ băng qua trong hầm là sai ngữ cảnh và không thể hiện được thời tiết đêm mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.86`) được tách mask chính xác theo cạnh xiên của trụ hầm, `person #3` (`vis=1.00`, 44×137 px) ôm sát vật thể; tuy nhiên bối cảnh ảnh không phù hợp kịch bản S-01.
- Cần cải thiện kịch bản: Loại trừ hoàn toàn khu vực hầm chui khi sinh dữ liệu kịch bản đêm mưa ngoài trời.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường phố dưới gầm cầu vượt, bên phải là cửa hàng tường gạch, bên trái có ghế đá và hàng rào cây. Bánh trước xe buýt trèo hẳn lên vỉa hè bên phải sát mặt tiền cửa hàng, đuôi xe chạm mép vỉa hè trái. Không có xe khác, không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, 49×153 px) có box và mask khớp sát, không sót nhãn.
- Cần cải thiện kịch bản: Sửa logic đặt xe buýt theo đúng tâm làn đường (không cho bánh xe leo lên vỉa hè) và bổ sung thêm người/xe trên phố.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Lỗi mô phỏng nghiêm trọng nhất lô:** bên trong hầm chui, xe buýt bị sinh đè thẳng vào trụ bê tông lớn ở giữa — trụ bê tông đâm xuyên qua thân xe, chia đôi xe buýt thành hai khúc! Ngoài ra người đi bộ đứng ngay trước trụ bê tông tối màu nên độ tương phản rất thấp, và hoàn toàn sai kịch bản đêm mưa.
- Nhận xét nhãn: Dù mask của `bus #1` (`vis=0.66`) tách đúng hai nửa bị trụ cắt và box vẫn bao cả 2 phần (gồm cả vùng trụ bê tông ở giữa), nhưng vì đối tượng bị lỗi vật lý xuyên tường nên **cần loại bỏ hoàn toàn ảnh này** khỏi tập huấn luyện. `person #3` (`vis=1.00`) sát vật thể.
- Cần cải thiện kịch bản: Bắt buộc bật kiểm tra va chạm (collision check) khi spawn actor trong CARLA và loại bỏ các waypoint trong đường hầm.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Khu vực vạch kẻ sang đường (zebra crossing) tại vòng xuyến/giao lộ — bối cảnh hợp lý nhất để người đi bộ băng qua đường. Có xe con bật đèn pha ló ra sau đầu xe buýt bên phải. Tuy vậy tổng thể ảnh khá tối, vẫn không thấy hạt mưa rơi và xe buýt vẫn nằm vuông góc giữa giao lộ.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, 57×36 px, che khuất một phần rõ ràng) đều là nhãn chất lượng tốt nên giữ. Riêng `car #2` (`bbox=[294, 283, 3, 3]`, `px=7`, `vis=0.002`) chỉ là một chấm siêu nhỏ 3×3 px bên cạnh bánh sau xe buýt — nhãn nhiễu cần lọc bỏ ngay.
- Cần cải thiện kịch bản: Nhân rộng các bối cảnh có vạch kẻ sang đường như ảnh này, tăng nhẹ ánh sáng đèn đường/đèn pha, thêm hạt mưa và lọc bỏ các nhãn có `vis < 0.15` hoặc nhỏ hơn 20×20 px.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đoạn đường dưới gầm cầu vượt (rất giống bối cảnh ảnh 20). Bánh trước xe buýt chạm sát vỉa hè bên phải, mặt đường lộ rõ các ô vuông phản chiếu nhân tạo, không thấy mưa rơi. Ở rất xa phía bên trái dưới gầm cầu có một xe con nhỏ xíu.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, 48×146 px) sát biên, chính xác. Riêng `car #4` (`bbox=[113, 230, 9, 4]`, `px=27`, `vis=1.00`) dù không bị che nhưng kích thước chỉ 9×4 px (27 pixel), quá nhỏ để nhận dạng trên ảnh 960×540 — nên lọc bỏ theo ngưỡng kích thước tối thiểu (~20×20 px).
- Cần cải thiện kịch bản: Bổ sung điều kiện lọc nhãn theo kích thước pixel tối thiểu (không chỉ lọc theo `visibility`), tránh lặp lại góc chụp dưới gầm cầu và đặt thêm xe ở khoảng cách trung bình (15–40 m).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn dốc vào hầm chui bị kẹp giữa hai bức tường cao (tường tối đen bên trái và tường đá bên phải). Xe buýt bị nhét ngang giữa hai bức tường hẹp, phần đuôi bị tường trái cắt/lồng vào sâu khoảng 20%. Khung hình quá tối ở nửa trái, không thấy mưa và hoàn toàn phi thực tế.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) bị cắt cụt phần đuôi bởi bức tường đen bên trái do lỗi spawn xuyên tường, nên loại bỏ ảnh này thay vì đưa vào tập train; `person #3` (`vis=1.00`, 29×131 px) box bám sát.
- Cần cải thiện kịch bản: Loại bỏ toàn bộ đoạn đường hầm và dốc dẫn vào hầm khỏi tập waypoint, đồng thời bật kiểm tra va chạm với tường chắn hai bên.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố trước khu chung cư (lặp lại bối cảnh ảnh 12). Điểm tích cực là có thêm người đi bộ thứ hai (`person #29`, mặc áo sơ mi kẻ caro) trên vỉa hè bên phải giúp tăng đa dạng đối tượng. Tuy nhiên xe buýt vẫn chắn ngang vạch vàng đôi, không có ô tô nào khác và không thấy hạt mưa rơi.
- Nhận xét nhãn: Cả 3 nhãn `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`, 53×152 px) và `person #29` (`vis=1.00`, 40×92 px) đều có box và mask rất sát, sạch, nên giữ toàn bộ.
- Cần cải thiện kịch bản: Tăng tỷ lệ xuất hiện nhiều người đi bộ đa dạng như ảnh này trên toàn lô, nhưng thay đổi bối cảnh/bản đồ để tránh trùng lặp với ảnh 12 và cho thêm xe cộ lưu thông.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có dải phân cách bên trái và cột đèn giao thông màu trắng bên phải. Đầu và gương chiếu hậu xe buýt đặt sát rạt/chồng nhẹ lên cột đèn giao thông trắng bên phải. Không có xe cộ hay người đi bộ khác quanh ngã tư, không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, 40×131 px) có box và mask chính xác, không bị sót vật thể.
- Cần cải thiện kịch bản: Kiểm tra khoảng trống xung quanh cột đèn/biển báo trước khi đặt xe buýt, thêm xe dừng chờ ở ngã tư và tăng hiệu ứng mưa/sương.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại lần thứ 6 đúng đoạn đường có tường đá chắn bên phải (giống ảnh 02, 04, 13, 14, 15). Đầu xe buýt chiếu đèn pha thẳng vào tường đá, đuôi xe nhô sang dải phân cách trái. Người đi bộ đi phía trước đầu xe, mặt đường ẩm nhưng không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, 38×117 px) chuẩn xác. Riêng `car #2` (`bbox=[295, 278, 81, 11]`, `px=428`, `vis=0.094`) chỉ lộ dải gầm xe mỏng 11 px kèm ánh đèn hậu dưới đuôi xe buýt — độ hiển thị quá thấp (< 10%), cần lọc bỏ để tránh nhiễu.
- Cần cải thiện kịch bản: Giảm mạnh việc lấy mẫu lặp lại trên đoạn đường tường đá, sửa góc đặt xe buýt song song làn đường và áp dụng lọc nhãn tự động theo ngưỡng `visibility`.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Vị trí đặt xe buýt phi thực tế và lỗi va chạm/xuyên vật thể:** Ở 30/30 ảnh, xe buýt luôn bị đặt chắn vuông góc 90° ngang đường (kể cả trong hầm chui ở ảnh 08, 22, 24 và dốc hầm ở ảnh 27), thường xuyên đâm xuyên trụ hầm (ảnh 24), xuyên cây xanh (ảnh 02), chạm cột đèn (ảnh 15, 29), cắm đầu sát tường chắn (ảnh 13, 27, 30) hoặc leo bánh lên vỉa hè/dải phân cách (ảnh 04, 05, 10, 23).
  2. **Thiếu đa dạng nghiêm trọng về người đi bộ, mật độ giao thông và bối cảnh:** Đúng 1 model người đi bộ (`person #3`) lặp lại ở cả 30/30 ảnh và luôn đi hoàn toàn ở phía trước xe buýt (`vis ≈ 1.0`), chỉ có 2/30 ảnh (16, 28) có thêm người thứ hai; 20/30 ảnh chỉ hiển thị đúng 1 xe buýt và 1 người (rất thưa so với yêu cầu 40 xe / 20 người); nhiều bối cảnh Town03 bị lặp lại liên tục (đoạn tường đá phải lặp 6 lần ở ảnh 02, 04, 13, 14, 15, 30; hầm chui lặp 4 lần; gầm cầu vượt lặp 3 lần).
  3. **Thời tiết "đêm mưa" chưa đạt và tồn tại nhãn nhiễu kích thước/visibility cực nhỏ:** Hầu hết ảnh không thấy hạt mưa rơi hay sương mù, chỉ có mặt đường ẩm bóng (nhiều ảnh lộ vân phản chiếu ô vuông giả như ảnh 11, 17, 26). Nhãn tự động giữ lại nhiều `car` chỉ lộ vài pixel dưới gầm xe buýt hoặc ở quá xa (`car #2` 3×3 px ở ảnh 25, 6×2 px ở ảnh 21, 38×9 px ở ảnh 08, 80×6 px ở ảnh 13, 81×11 px ở ảnh 30; `car #4` 77×5 px ở ảnh 05 và 9×4 px ở ảnh 26), gây nhiễu khi huấn luyện mô hình 2D.
- Tình huống còn thiếu:
  - **Ca người đi bộ bị che khuất một phần (`vis` từ 0.2 đến 0.7):** Người mới ló đầu hoặc nửa thân bước ra từ phía sau đầu/đuôi xe buýt (đúng tinh thần ca hiếm nguy hiểm của S-01, nhưng hiện tại cả 30 ảnh người chính đều lộ 100% trước thân xe).
  - **Đa dạng nhóm người và phương tiện:** Thiếu trẻ em, người cao tuổi, người mặc áo mưa/cầm ô/đồ tối màu, nhóm nhiều người băng qua cùng lúc, xe máy/xe đạp và bối cảnh đường phố đông đúc kiểu Việt Nam (ngõ hẹp, giờ tan tầm).
  - **Đa dạng góc nhìn, khoảng cách và thời tiết/ánh sáng:** Thiếu xe buýt đỗ song song sát lề đường hoặc xoay góc xiên 15°–60°; thiếu mưa lớn có vệt hạt mưa/nước đọng trên kính lái, sương mù dày, ban ngày và ngược sáng/chói đèn pha xe đối diện.
- Đề xuất kịch bản cho lần chạy sau:
  - **Sửa logic đặt xe & kiểm tra va chạm:** Đặt xe buýt đỗ song song lề đường hoặc rẽ ở góc 15°–45° hợp lệ theo làn, bật collision check với cột, cây, tường, vỉa hè; loại bỏ toàn bộ waypoint trong hầm chui và dốc hầm.
  - **Tạo chuỗi frame che khuất thật & đa dạng hóa actor:** Cho người đi bộ xuất phát từ sau xe buýt và ghi lại nhiều thời điểm để có đủ mức `visibility` (0.2–1.0); ngẫu nhiên hóa blueprint người đi bộ (độ tuổi, trang phục, hướng đi) và spawn thêm xe/người ở các làn xung quanh trong tầm nhìn camera.
  - **Nâng cấp thời tiết, ánh sáng và bản đồ:** Tăng `precipitation` lên 60–80, `precipitation_deposits` (vũng nước) 50–70, `fog_density` 25–40; đa dạng hóa góc mặt trời (ban ngày, chập tối −2° đến −8°, đêm có đèn pha ngược chiều) và chạy trên nhiều bản đồ (Town01, Town02, Town05, Town10HD) với nhiều seed khác nhau.
  - **Hậu xử lý lọc nhãn tự động:** Loại bỏ hoặc gán cờ `ignore` cho mọi box có `visibility < 0.15` hoặc kích thước nhỏ hơn `20×20 px` (`visible_pixels < 200`) để làm sạch dữ liệu huấn luyện.
