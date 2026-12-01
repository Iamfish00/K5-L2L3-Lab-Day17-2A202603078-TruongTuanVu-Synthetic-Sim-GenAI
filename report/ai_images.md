# Ảnh sinh bằng AI

Đợt đầu sinh **25 ảnh** kích thước 768 × 432 px bằng **Stable Diffusion 1.5** (`stable-diffusion-v1-5/stable-diffusion-v1-5`) qua Diffusers. Loại 2 ảnh ngay khi lọc vì quá mờ hoặc xe bị méo, dính vào nhau. Sau khi rà lại kịch bản, thay 23 ảnh còn lại bằng ảnh mới.

Đợt thay thế sinh và giữ **20 ảnh** kích thước 1672 × 941 px bằng **OpenAI ImageGen**. Bộ nộp có 4 ảnh mỗi nhóm G1–G5, từ `_01.png` đến `_04.png`. Tổng hai đợt sinh thành công 45 ảnh.

Bộ mới có **162 box** gồm 101 `person`, 44 `car` và 17 `bus`. Box theo phần vật thể nhìn thấy và đánh dấu `occluded` khi có che khuất. [Nhãn CVAT](../ai_images/boxes.xml)

## Lỗi ảnh AI và cách xử lý

Đợt đầu thường sinh trẻ đi xe hai bánh ở G1, nhòe đèn ở G2, thiếu ô tô đỗ ở G3, đường trống ở G4 và xe dính nhau ở G5. Prompt mới mô tả rõ hành động, vị trí từng đối tượng và góc máy ngang tầm kính chắn gió. Rà từng ảnh trước khi gán lại box.

## So với CARLA

Ảnh AI mở rộng bối cảnh sang ngõ hẹp, giờ tan tầm, sương mù và ngược sáng. Mưa và phản xạ mặt đường ở G2 cũng dễ thấy hơn trong lô CARLA. CARLA giữ bố cục S-01 ổn định hơn và xuất sẵn box, mask cùng visibility. Ảnh AI cần kiểm tra độ sát prompt, hình dáng vật thể và gán nhãn riêng.

## Prompt theo nhóm

### lần đầu
- **G1** `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
- **G2** `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
- **G3** `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
- **G4** `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
- **G5** `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`

### lần hai

- **G1** `Realistic dashcam photo on a Vietnamese residential street, a child on foot stepping out from behind a parked bus.`
- **G2** `Realistic dashcam photo on a Vietnamese street at night in heavy rain, a pedestrian crossing at a zebra crossing, wet road reflections.`
- **G3** `Realistic daytime dashcam photo in a narrow Vietnamese alley, parked cars and several pedestrians walking past them.`
- **G4** `Realistic dashcam photo on a Vietnamese road in fog or low-sun backlight, a bus and cars ahead, a pedestrian on the roadside.`
- **G5** `Realistic dashcam photo on a busy Vietnamese avenue at rush hour, buses and cars in slow traffic, pedestrians at a crossing.`
