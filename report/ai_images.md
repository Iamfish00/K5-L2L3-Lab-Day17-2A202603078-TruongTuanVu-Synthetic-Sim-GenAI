# Ảnh sinh bằng AI

Đợt đầu sinh **25 ảnh** kích thước 768 × 432 px trên Google Colab bằng **Stable Diffusion 1.5** (`stable-diffusion-v1-5/stable-diffusion-v1-5`) qua Diffusers. Loại 2 ảnh ngay khi lọc vì quá mờ hoặc xe bị méo, dính vào nhau. Sau khi rà lại kịch bản, thay 23 ảnh còn lại bằng ảnh mới.

Đợt thay thế sinh và giữ **20 ảnh** kích thước 1672 × 941 px bằng **OpenAI ImageGen** tích hợp trong Codex. Bộ nộp có 4 ảnh mỗi nhóm G1–G5, từ `_01.png` đến `_04.png`. Tổng hai đợt sinh thành công 45 ảnh.

Bộ mới có **162 box** gồm 101 `person`, 44 `car` và 17 `bus`. Box theo phần vật thể nhìn thấy và đánh dấu `occluded` khi có che khuất. [Nhãn CVAT](../ai_images/boxes.xml)

## Lỗi ảnh AI và cách xử lý

Đợt đầu thường sinh trẻ đi xe hai bánh ở G1, nhòe đèn ở G2, thiếu ô tô đỗ ở G3, đường trống ở G4 và xe dính nhau ở G5. Prompt mới mô tả rõ hành động, vị trí từng đối tượng và góc máy ngang tầm kính chắn gió. Rà từng ảnh trước khi gán lại box.

## So với CARLA

Ảnh AI mở rộng bối cảnh sang ngõ hẹp, giờ tan tầm, sương mù và ngược sáng. Mưa và phản xạ mặt đường ở G2 cũng dễ thấy hơn trong lô CARLA. CARLA giữ bố cục S-01 ổn định hơn và xuất sẵn box, mask cùng visibility. Ảnh AI cần kiểm tra độ sát prompt, hình dáng vật thể và gán nhãn riêng.

## Prompt đã dùng

<details>
<summary>5 prompt Stable Diffusion ở đợt đầu</summary>

- **G1** `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
- **G2** `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
- **G3** `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
- **G4** `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
- **G5** `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`

</details>

<details>
<summary>Prompt đầy đủ của 20 ảnh ImageGen</summary>

Mỗi prompt ghép phần chung dưới đây với mô tả của ảnh tương ứng.

> Create a single photorealistic landscape 16:9 dashcam photograph, photographed from inside a car at windshield height, about 1.55 meters above a real Vietnamese road, with the faintest edge of its hood at the bottom. Wide straight-ahead view. Coherent road perspective, believable anatomy and clearly separable vehicle and person silhouettes. Ordinary realistic dashcam color and exposure. No captions, timestamp, watermark, border, split panels, conspicuous logos or readable license plates.

### G1

- `g1_01.png` A supervised school road-safety lesson in a quiet Hanoi residential street on an overcast afternoon. The street is temporarily closed to moving traffic. A blue-and-cream city bus is parked parallel to the right curb. At a clearly marked pedestrian crossing, a schoolchild with a yellow backpack on foot steps into view just beyond the stationary bus's rear corner. An adult teacher stands on the sidewalk beside the crossing. Show all subjects safely separated from the stationary camera car and any parked vehicle. Quiet tube houses and potted plants.
- `g1_02.png` Morning in a residential Da Nang street. Parked white and green city bus resting parallel to the left curb, clearly recognizable long passenger body. A child in a white shirt, navy shorts and red backpack walks into view from directly behind the bus, first step toward the road in profile. The child is on foot with hands free. A parked compact sedan farther up, stopped dashcam 13 meters back. Visible relationship between the bus corner and the partially occluded child.
- `g1_03.png` Daytime Huế near a small school. A full-sized yellow school bus parked curbside on the right, seen mainly from behind. A young pupil in a light blue shirt and purple backpack steps on foot from behind its right corner into the adjacent marked crossing, first foot visible next to the bus corner and other foot partly obscured. Dashcam in stationary car about 12 meters away, clear shape and scale of pupil relative to bus.
- `g1_04.png` Can Tho quiet neighborhood in late afternoon. A red-and-white passenger bus parked on the left beside a low concrete curb. A Vietnamese schoolchild in an orange jacket and dark trousers walking out from behind the rear corner of that bus, one foot planted on the roadway and one shoulder still behind the bus edge. Camera car waiting well back, one parked charcoal compact car across the street, potted plants and low homes.

### G2

- `g2_01.png` Hanoi avenue at night and raining. A Vietnamese adult on foot in a yellow rain poncho is crossing a white zebra crossing from right to left and is cleanly visible in side profile about 12 meters ahead. A dark sedan waits at the far side of the crossing. Fine visible rain streaks and small reflections of amber streetlights on wet asphalt. Sharp frozen dashcam exposure so the pedestrian is clearly legible.
- `g2_02.png` Da Nang residential intersection at night, steady rain. Two pedestrians on foot under separate umbrellas cross left to right on a marked zebra crossing, both legs visible. A stopped silver compact sedan and a blue city bus wait beyond. Moderate headlight luminance, wet surface with realistic reflections, raindrops near upper windshield edges only.
- `g2_03.png` Nighttime in Huế during a rainstorm, a pedestrian in a blue raincoat without an umbrella crosses a modest street at a zebra crossing. A white minivan waits on the opposite side. Single faint red storefront light, warm street lamps, wet pavement with shallow reflections and visible fine rain. Freeze the pedestrian distinctly and avoid smear or blown lights.
- `g2_04.png` Ho Chi Minh City late evening, streetlamps in the rain. A Vietnamese adult in a red jacket walks across a zebra crossing about 15 meters ahead, with one waiting car and parked bus further away. Wet dark asphalt reflects lights, visible rainfall, naturally low exposure with clearly defined pedestrian and wheels.

### G3

- `g3_01.png` Sunny Hanoi residential alley, narrow but wide enough for a car. Two recognizable compact cars parked noses toward the camera at different distances along the sides. Three distinctly separated adult pedestrians walking on foot around them, one closer at left, two toward the bend. Tube houses, weathered plaster, modest potted plants.
- `g3_02.png` Overcast midmorning down a one-lane Ho Chi Minh City alley. Left curb has a parked white small van, right has a parked red compact car farther down. Two people walk toward the camera along left and right walls, a third walks away further ahead. Authentic neighborhood architecture, no dense distracting clutter.
- `g3_03.png` Huế narrow residential lane in warm afternoon daylight. One blue hatchback parked just inside a left-side doorway recess and one silver sedan parked at the right curb, body shapes visible with generous separation. Three adults on foot walking past them along the sides. Street camera at windshield height, building facades frame the vanishing point.
- `g3_04.png` Daytime Da Nang neighborhood alley, school-day morning. Two parked small cars clearly recognizable, a white compact SUV on the left close to the camera and a burgundy small hatchback farther along the right. Several adults at different distances walking on foot, two readable full-body silhouettes without overlap, low homes and ordinary awnings.

### G4

- `g4_01.png` Vietnamese road near Da Lat at dawn in real gray fog. Visible blue passenger bus ahead about 25 meters, visible white hatchback parked near the right shoulder, and one Vietnamese adult walking along the right shoulder in a dark jacket. Clear foreground shapes and gradually fading background, mist and soft wet road.
- `g4_02.png` Early morning fog on a two-lane road near Huế, white minibus ahead with rear visible, silver compact car approaching in opposite lane, and a roadside pedestrian in a blue jacket on left pavement. Dense background fog with enough foreground contrast to recognize all three road users.
- `g4_03.png` At the edge of Ho Chi Minh City shortly before sunset, the low sun directly behind a recognizable red-and-white city bus ahead, strong side and backlight on a silver sedan, one distinct pedestrian in dark silhouette on the right curb. Warm glare confined near the sun, wide readable view.
- `g4_04.png` Near Da Nang, fog softens distant utility poles above a two-lane road. Green medium passenger bus moving away ahead, a gray hatchback parked on left shoulder and one pedestrian walking on the right shoulder, separated shapes and believable distance, gentle contrast fading into fog.

### G5

- `g5_01.png` Evening rush hour on a Hanoi avenue at windshield height in the lane at a red light. Two full-size city buses in separate lanes, six clearly distinct sedans or compact SUVs and four adult pedestrians crossing at a near zebra crossing. Moderately dense plausible congestion, normal eye-level view, lights just coming on.
- `g5_02.png` Ho Chi Minh City commuting hour in golden afternoon light. Wide centered windshield view from a stopped car. Two colorful city buses and a row of compact cars in slow traffic with small gaps between them. Multiple clearly visible adult pedestrians near the crosswalk. Ordinary streetfront architecture, no panoramic aerial view.
- `g5_03.png` Da Nang city center at weekday evening rush hour. Dashcam behind a queue on a wide urban avenue. A city bus pulls near a stop on the right, another bus is clearly visible on the left, several cars in queue with separate outlines, pedestrians cross at the traffic signal. Slightly overcast with realistic street texture.
- `g5_04.png` Can Tho around market closing time at afternoon rush hour. Traffic slow at windshield height. A blue city bus and white minibus, several clearly distinct cars on the roadway and visible pedestrians walking near the market crossing, with only a few background scooters. Eye-level candid documentary style, physically realistic geometry and markings.

</details>
