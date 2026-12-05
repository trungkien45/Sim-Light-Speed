# Sim Light Speed

Bộ mô phỏng tương đối tính tốc độ ánh sáng chạy hoàn toàn trên trình duyệt, sử dụng Three.js và giao diện WebGL.

## Các mô phỏng

### [Mô phỏng đường hầm lượng tử](./Quantum_Tunneling.html)

Quan sát hạt lượng tử trong buồng sóng và thực hiện phép đo để mô phỏng xác suất xuyên hầm qua hàng rào thế năng.

### [Mô phỏng vận tốc tức thời](./instant.html)

Điều chỉnh trực tiếp vận tốc tàu theo hệ số `β = v/c` để quan sát:

- Hệ số Lorentz `γ`
- Giãn nở thời gian
- Co ngắn chiều dài
- Hiệu ứng quang học khi tàu tiến gần vận tốc ánh sáng
- Các mức vận tốc mẫu từ nghỉ đến `c`

### [Mô phỏng gia tốc](./rindler.html)

Điều khiển gia tốc tích lũy và chuyển động hypebol:

- Đốt động cơ tiến hoặc hãm phanh
- Đặt mức gia tốc từ `0.1 g` đến `50.000 g`
- Theo dõi thời gian riêng, thời gian Trái Đất và quãng đường
- Quan sát độ co ngắn không gian, độ nhanh và chân trời Rindler
- Lộ trình mẫu đến Alpha Centauri

### [Bọt lượng tử và bọt vũ trụ](./foam.html)

Quan sát các bọt lượng tử sinh diệt trên lưới không-thời gian và kích hoạt bọt vũ trụ để xem nó phình lớn. Có thể điều chỉnh tốc độ mô phỏng, biên độ thăng giáng và xoay/zoom góc nhìn.

### [Bọt lượng tử với Big Freeze](./foam1.html)

Phiên bản mở rộng của mô phỏng bọt: bọt vũ trụ có thể nguội dần, đổi màu, mờ đi và tan vào lưới không-thời gian. Có nút **Big Freeze** để bắt đầu quá trình này và chỉ số nhiệt độ lõi.

## Chạy dự án

Không cần cài đặt build tool. Có thể mở trực tiếp các file HTML bằng trình duyệt:

```text
instant.html
rindler.html
Quantum_Tunneling.html
foam.html
foam1.html
```

Để tránh hạn chế của trình duyệt đối với tài nguyên ngoài và chạy ổn định hơn, có thể dùng máy chủ tĩnh:

```powershell
python -m http.server 8000
```

Sau đó truy cập:

- <http://localhost:8000/index.html>
- <http://localhost:8000/instant.html>
- <http://localhost:8000/rindler.html>
- <http://localhost:8000/Quantum_Tunneling.html>
- <http://localhost:8000/foam.html>
- <http://localhost:8000/foam1.html>

## Điều khiển chung

- Kéo chuột hoặc dùng phím mũi tên/WASD để xoay góc nhìn.
- Dùng thanh trượt để thay đổi vận tốc hoặc gia tốc.
- Bấm nút `Ẩn HUD` để che/hiện giao diện đo lường.
- Bấm `Reset` hoặc `Đặt lại` để đưa mô phỏng về trạng thái ban đầu.

## Công nghệ

- HTML5
- Tailwind CSS CDN
- Three.js r128
- JavaScript thuần
