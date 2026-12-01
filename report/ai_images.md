# Ảnh sinh bằng AI

- **Model / công cụ:**
  - Thử nghiệm ban đầu: `Stable Diffusion v1.5` (`stable-diffusion-v1-5/stable-diffusion-v1-5` trên Google Colab T4 GPU, giấy phép CreativeML OpenRAIL-M) — đã loại toàn bộ do chất lượng thấp.
  - Bộ ảnh giữ lại (20 ảnh): Mô hình sinh ảnh **Google Gemini (Gemini Image Generation)**, chuẩn hóa đồng nhất về định dạng JPEG `1376×768` (tỷ lệ 16:9).

- **Prompt (ghi các prompt đã dùng):**
  - *Cấu trúc chung cho mọi nhóm:* `Front car dashcam photo, 16:9, ..., photorealistic, no text overlay` (góc nhìn camera hành trình trên ô tô, không chèn chữ/HUD).
  - **G1 — Trẻ em xuất hiện từ sau xe buýt đang đỗ (`g1_01.jpg`–`g1_04.jpg`):**
    - `g1_01`: `daytime Vietnamese residential street, a blue-and-white Vietnamese city bus parked along the right curb, a young schoolchild wearing a backpack stepping out into the road from behind the front of the parked bus, a grey sedan parked ahead on the left`
    - `g1_02`: `overcast daytime Vietnamese street near a school, a yellow-and-green city bus stopped on the right side of the road, a small child emerging half-visible from behind the rear corner of the parked bus about to cross, an oncoming white car in the left lane`
    - `g1_03`: `late afternoon warm sunlight on a Vietnamese urban street, a parked city bus on the right curb, two children with backpacks stepping out from behind the parked bus into the lane, a silver hatchback car driving ahead in the distance`
    - `g1_04`: `bright daytime Vietnamese residential avenue, a parked passenger bus on the right curb, a child in casual clothes stepping out from behind the nose of the bus, a black SUV driving in the left lane`
  - **G2 — Đêm mưa, người băng qua đường (`g2_01.jpg`–`g2_04.jpg`):**
    - `g2_01`: `Hanoi street at night in heavy rain, visible rain streaks and glowing reflections on wet asphalt, a pedestrian wearing a raincoat crossing the zebra crosswalk ahead, car headlights illuminating the rain, a dark sedan parked along the right curb`
    - `g2_02`: `nighttime heavy rain on a Vietnamese urban street, raindrops on the edges of the windshield, a pedestrian holding an umbrella crossing the wet street ahead illuminated by headlights, two cars with glowing lights in the adjacent lane`
    - `g2_03`: `Hanoi intersection at night in pouring rain, two pedestrians in raincoats crossing the wet crosswalk in front of a stopped city bus and a silver sedan with headlights on, vivid red and yellow reflections on wet pavement`
    - `g2_04`: `dark rainy Vietnamese city street at night, heavy rain streaks, a pedestrian in dark clothes crossing the wet road near a city bus in the next lane, glowing red brake lights reflecting on wet asphalt`
  - **G3 — Ngõ hẹp ban ngày, nhiều người và xe đỗ (`g3_01.jpg`–`g3_04.jpg`):**
    - `g3_01`: `bright daytime narrow Hanoi residential alley, two sedan cars parked tightly along the right wall, three Vietnamese pedestrians walking along the narrow lane ahead, tube houses and overhead wires`
    - `g3_02`: `overcast daytime narrow Vietnamese neighborhood alley with tube houses and overhead wires, cars parked on both sides leaving a tight passage, two pedestrians walking between the parked cars`
    - `g3_03`: `daytime narrow Vietnamese side street, a white delivery van and a compact car parked along the left side, two local people carrying grocery bags walking across the alley`
    - `g3_04`: `narrow Vietnamese alley with small storefronts in daytime, a silver car parked in front of a shop, two pedestrians walking ahead and one person riding a motorbike toward the camera`
  - **G4 — Sương mù hoặc ngược sáng (`g4_01.jpg`–`g4_04.jpg`):**
    - `g4_01` *(sương mù)*: `early morning Vietnamese provincial road in dense white fog, low visibility, a passenger bus and two cars ahead partially obscured by thick mist with glowing taillights, a person walking on the right roadside`
    - `g4_02` *(sương mù)*: `Vietnamese suburban mountain highway enveloped in heavy fog, a white coach bus and a dark sedan emerging hazily ahead with headlights on, a pedestrian walking along the right shoulder in the mist`
    - `g4_03` *(sương mù)*: `misty Vietnamese town street at dawn with thick fog, a green city bus driving ahead in the haze, a pedestrian crossing the road ahead in low-contrast fog, a white car in the left lane`
    - `g4_04` *(ngược sáng)*: `late afternoon Vietnamese road with strong low sun shining directly into the dashcam causing bright lens flare and glare, dark backlit silhouettes of a city bus, two cars ahead, and a pedestrian on the roadside`
  - **G5 — Giờ tan tầm đông đúc (`g5_01.jpg`–`g5_04.jpg`):**
    - `g5_01`: `crowded Hanoi boulevard at late afternoon rush hour, a red-and-yellow city bus in the right lane, four cars in slow-moving traffic ahead, several pedestrians crossing at the intersection crosswalk`
    - `g5_02`: `busy Ho Chi Minh City intersection at rush hour, two blue-and-white city buses, multiple sedans and SUVs queued at the traffic light, pedestrians walking across the zebra crossing in front`
    - `g5_03`: `crowded Vietnamese city avenue at 5:30 PM rush hour, a city bus alongside several cars, pedestrians waiting by the right curb and two people crossing the crosswalk ahead`
    - `g5_04`: `busy Vietnamese urban street at dusk rush hour with headlights and brake lights turning on, a city bus, several cars in adjacent lanes, pedestrians crossing near the crosswalk`

- **Số ảnh sinh ra:** 55 ảnh *(35 ảnh thử nghiệm bằng Stable Diffusion v1.5 + 20 ảnh bằng Gemini)* — **Số ảnh giữ lại:** **20 ảnh** *(đủ 5 nhóm G1–G5, mỗi nhóm 4 ảnh; đã loại bỏ 35 ảnh từ lô SD 1.5 do biến dạng nặng và không đạt góc dashcam)*.

- **Lỗi thường gặp ở ảnh AI:**
  - **Ở model đời cũ (SD 1.5):** Hình thể người đi bộ/trẻ em biến dạng, thân xe buýt và ô tô bị méo hoặc ghép hai đầu, góc chụp thường lệch sang chụp bên lề đường thay vì góc dashcam.
  - **Ở model đời mới (Gemini):** Tổng thể rất chân thực nhưng khi phóng to vẫn có lỗi chữ/biển số (chữ pha Việt–Anh như `"XE BUÝT CITY"` ở `g1_01.jpg`, biển hiệu nhỏ hoặc biển số xe ở xa bị sai nét/méo chữ), một số chi tiết nhỏ ở xa trong đám đông giờ tan tầm (`g5_01`–`g5_04`) hơi dính vào nhau hoặc mờ, và góc phải dưới một số ảnh có watermark nhỏ của công cụ sinh ảnh.

- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Hơn ảnh CARLA:**
    - **Tính chân thực & bối cảnh Việt Nam:** Tái hiện rất đúng đặc trưng đường phố Việt Nam (nhà ống, dây điện, ngõ hẹp, biển hiệu tiếng Việt, xe buýt nội đô, học sinh, xe máy) — điều mà bản đồ phương Tây như CARLA Town03 không có.
    - **Thời tiết & ánh sáng tự nhiên:** Có vệt mưa rơi thật, giọt nước trên kính lái, phản chiếu ánh đèn đêm tự nhiên (không có vân ô vuông phản chiếu giả như CARLA), sương mù dày và ngược sáng hoàng hôn chói lóa.
    - **Đa dạng đối tượng & bố cục hợp lý:** Đa dạng độ tuổi, trang phục (trẻ em, người mặc áo mưa, cầm ô, đi xe máy), xe buýt đỗ/chạy đúng làn đường, không gặp lỗi vật lý xuyên trụ/xuyên cây hay lặp lại cùng một model người như lô CARLA.
  - **Kém ảnh CARLA:**
    - **Không có nhãn tự động đa dạng:** Phải tự gán bounding box 2D thủ công (tốn công sức, dễ sai lệch chủ quan khi cảnh đông người như G5), không có sẵn instance/semantic segmentation mask, chỉ số `visibility` chính xác, depth hay LiDAR.
    - **Khó kiểm soát chính xác tham số hình học & chuỗi thời gian:** Không thể cố định chính xác thông số camera (độ cao 1,6 m, pitch −5°, FOV 90°), khoảng cách vật thể (10–12 m), hay sinh chuỗi frame liên tiếp theo thời gian của cùng một tình huống để huấn luyện tracking.
    - **Vẫn tiềm ẩn lỗi chi tiết (artifacts):** Biển số/chữ sai, chi tiết ở xa không nhất quán về vật lý nên vẫn cần bước rà soát và lọc thủ công trước khi dùng để huấn luyện.
