# Ảnh sinh bằng AI

- Model / công cụ: sdxl-turbo / kaggle notebook
- Prompt (ghi các prompt đã dùng): 
  - G1: dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus, front windshield perspective, wide angle lens, daytime, Vietnamese road markings, realistic photography, high detail, 4k
  - G2: dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections, car headlights glare, raindrops on windshield, motorbikes and cars, realistic night photography, wide angle
  - G3: dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime, Hanoi old quarter style street, motorbikes parked on sidewalk, utility poles, realistic dashcam footage, natural lighting
  - G4: dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside, low visibility, misty morning atmosphere, headlights turned on, realistic dashcam camera view, wide angle
  - G5: dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians, heavy traffic jam, dense motorbikes and buses, Hanoi or Ho Chi Minh city street, overcast day, realistic dashcam photo
- Số ảnh sinh ra: 30           Số ảnh giữ lại: 25 
- Lỗi thường gặp ở ảnh AI: các vật thể bị méo, biến dạng hoặc không đúng với thực tế.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Ảnh AI hơn ở độ đa dạng thời tiết
  - Ảnh AI kém ở khả năng kiểm soát kịch bản: không chọn được chính xác vị trí và số lượng vật thể, tình huống theo yêu cầu thường không xuất hiện; không có nhãn gốc sẵn như CARLA nên phải gán nhãn tay. Nếu muốn thực sự chính xác phải viết promt dài mà chưa chắc đã đúng theo yêu cầu.
