backlogs
A - Core Gameplay: Kéo line điều quân
A1. Kéo line từ tower A sang tower B để điều quân
Priority: P0

Estimate: M

User Story: Là người chơi, tôi kéo một đường (line) giữa 2 tower để ra lệnh quân di chuyển/chiếm đóng.

Acceptance Criteria:

Khi click/drag từ tower A sang tower B: hiện line preview.

Thả chuột/touch lên tower B: tạo lệnh điều quân.

Có trạng thái rõ: hợp lệ/không hợp lệ (ví dụ: không nối tới chính nó).

Có thể hủy lệnh (ESC / click ra ngoài).

Line hiển thị trong lúc lệnh còn hiệu lực (có thể là “đang chuyển quân”).

A2. Luồng điều quân: “phân bổ quân”
Priority: P0

Estimate: M

Story: Tôi quyết định gửi bao nhiêu quân từ A sang B (tập trung hay chia quân).

AC:

Có 3 mức nhanh (25% / 50% / 100%) hoặc slider (tuỳ UI).

Không cho gửi vượt quân hiện có.

UI feedback rõ quân sẽ còn lại bao nhiêu ở tower nguồn.

A3. Quy tắc va chạm & giao tranh realtime giữa unit
Priority: P0

Estimate: L

Story: Khi quân hai bên gặp nhau trên đường hoặc trong tower, sẽ giao tranh và tính sát thương.

AC:

Combat chạy realtime, không turn-based.

Có công thức sát thương tối thiểu (ATK/HP/Armor cơ bản).

Kết quả trận chiến ảnh hưởng ownership tower (chiếm hoặc thất bại).

“Mất quân là thật”: quân chết không tự hồi miễn phí trong trận.

A4. Camera/Zoom + chọn tower/đơn vị cơ bản
Priority: P1

Estimate: S

AC: Pan/zoom cơ bản, click tower để xem thông tin (owner, quân, tài nguyên).

B — Map Graph: Node–Edge + chọn vùng
B1. Bản đồ dạng graph: node (vùng) và edge (đường đi)
Priority: P0

Estimate: M

Story: Tôi thấy bản đồ chiến dịch là các node liên kết nhau, chỉ đi được theo edge.

AC:

Có ít nhất 5–10 node demo.

Node hiển thị trạng thái: chưa mở / đang mở / đã chiếm.

Edge thể hiện kết nối hợp lệ.

B2. Hệ “mở khóa node tiếp theo” khi chiếm vùng
Priority: P0

Estimate: S

AC: Chiếm xong node hiện tại → mở node kề (theo rule).

B3. Chọn vùng tấn công và vào trận
Priority: P0

Estimate: S

AC: Click node → màn “chuẩn bị” → start trận.

C— Units: 4 loại đơn vị cơ bản
C1. Định nghĩa stats & vai trò cho 4 unit
Priority: P0

Estimate: M

AC:

Mỗi unit có HP/ATK/speed/cost tối thiểu.

Mỗi unit có “vai trò” rõ:

Bộ binh: trụ giao tranh

Cung binh: DPS tầm xa

Pháo binh: sát thương cao nhưng chậm/đắt

Thợ xây: xây/sửa tower, hỗ trợ kinh tế/phòng thủ

Unit spawn/di chuyển theo lệnh line.

C2. Tuyển quân từ “nhà sinh lính”
Priority: P0

Estimate: M

AC: Tower loại “barracks/spawner” sinh unit theo tốc độ, có giới hạn tối đa (ví dụ: 5 con/tower như bạn từng nói trước đó trong hướng triển khai đơn giản).

D— Towers & Resource: Quản lý tài nguyên
D1. 3 nhóm tower cơ bản: kinh tế / phòng thủ / sinh quân
Priority: P0

Estimate: M

AC:

Tower kinh tế (đồng ruộng): tạo tài nguyên theo thời gian.

Tower phòng thủ (thành lũy): tăng phòng thủ/HP vùng.

Tower sinh quân (barracks): sinh unit.

Tower tấn công (tháp pháo): bắn kẻ địch trong vùng/đường.

D2. Tài nguyên cơ bản + tiêu hao khi tuyển quân/nâng cấp
Priority: P0

Estimate: M

AC: Có ít nhất 1 loại tài nguyên chính (Gold/Food), hiển thị UI, tăng theo đồng ruộng, giảm khi mua.

D3. Cơ chế chiếm vùng nhận bonus tài nguyên
Priority: P1

Estimate: S

AC: Chiếm node → nhận thưởng (tài nguyên/bonus).

E— King System: kỹ năng vua + vua là trung tâm
E1. “Vua” xuất hiện trong trận như một thực thể trung tâm
Priority: P0

Estimate: M

Story: Tôi cảm nhận vua là trung tâm (có thể không trực tiếp đánh, nhưng ảnh hưởng trận).

AC:

UI hiển thị “King status”.

Ít nhất 1 cơ chế ảnh hưởng trận (buff vùng / kỹ năng kích hoạt).

E2. Kỹ năng vua “ít nhưng chất” (2 kỹ năng cho Alpha)
Priority: P0

Estimate: M

AC:

Có cooldown rõ.

Có quyết định “dùng hay giữ”.

Ví dụ kỹ năng mẫu:

Royal Rally: buff tốc độ/ATK trong vùng ảnh hưởng X giây

Emergency Levy: gọi thêm lính nhanh nhưng tiêu hao tài nguyên lớn

E3. Nhiều loại vua (chỉ khung hệ thống, chưa cần nhiều content)
Priority: P1

Estimate: M

AC: Data-driven để sau này thêm “King Type” (skin/variant) không đụng code nhiều.

F — Hero/General System: trụ cột tướng (Pillar 3)
F1. Hệ phân cấp tướng (khung)
Priority: P1

Estimate: L

AC:

Đội trưởng: là “điểm tập kết” (gắn vào 1 node), không di chuyển.

Tướng: có thể di chuyển theo line, có aura/buff.

Đại tướng quân: buff mạnh hơn (chưa cần full content ở Alpha, nhưng có slot).

F2. Điều kiện mở khóa tướng qua “bệ đá” khi kéo line (đúng GDD)
Priority: P1

Estimate: M

AC:

Trên map có node/điểm “bệ đá”.

Khi kéo line tới bệ đá → kích hoạt điều kiện unlock.

Có thông báo + cập nhật meta.

F3. “Tướng chết → debuff” + vùng ảnh hưởng
Priority: P2

Estimate: M

AC: Khi tướng chết: áp debuff rõ (giảm morale/speed/production trong vùng).

G — Progression: nâng cấp đơn vị & công trình (Core loop “Phát triển”)
G1. Nâng cấp đơn vị theo cấp (Level 1→2→3)
Priority: P0

Estimate: M

AC: Tốn tài nguyên, tăng stats rõ ràng, hiển thị trước/sau.

G2. Nâng cấp tower (đồng ruộng / thành lũy / barracks / tháp pháo)
Priority: P1

Estimate: M

AC: Mỗi tower có 2 cấp demo, nâng cấp thay đổi hiệu quả.

H — Campaign PVE tuyến tính + học cơ chế (Pillar 5)
H1. Campaign tuyến tính: 6–10 màn (Alpha)
Priority: P0

Estimate: L

AC:

Màn 1–2 tutorial (thiếu thốn/căng thẳng).

Màn giữa bắt đầu “lựa chọn khó”.

Màn cuối cho cảm giác “kiểm soát cục diện”.

H2. Mission objectives đa dạng tối thiểu
Priority: P1

Estimate: M

AC: Có ít nhất 3 kiểu: chiếm X node, giữ node Y trong Z phút, tiêu diệt tháp pháo.

H3. Kịch bản cốt truyện “phục vụ gameplay”
Priority: P2

Estimate: M

AC: Mỗi mission có 1 đoạn narrative ngắn (text) giải thích mục tiêu.

I — UX/UI + Feedback “rõ ràng realtime” (Pillar 1)
I1. UI hiển thị: tài nguyên, quân ở mỗi tower, trạng thái chiếm
Priority: P0

Estimate: M

AC: Người chơi nhìn 1 màn hiểu ngay đang có bao nhiêu tài nguyên/quân/ai sở hữu.

I2. Feedback line: màu/độ dày/animation thể hiện dòng quân
Priority: P1

Estimate: S

AC: Có phản hồi rõ khi quân đang chạy trên line.

I3. Thất bại nhẹ → học → tối ưu (telemetry đơn giản)
Priority: P2

Estimate: S

AC: Sau thua hiện gợi ý 1–2 tips theo rule đơn giản (ví dụ thiếu tài nguyên, chia quân quá mỏng).

J — Monetization “không p2w” (Skin + Pack hero theo GDD)
J1. Skin vua & map (cosmetic)
Priority: P2

Estimate: S

AC: Hệ skin thay đổi hình ảnh, không đổi stats.

J2. Pack nhân vật (hero) – chỉ mở content, không pay-to-win
Priority: P3

Estimate: M

AC: Pack mở “hero chất”, nhưng cân bằng: hero có trade-off, không áp đảo.

Backlog theo mức ưu tiên (để bạn đọc nhanh)
P0 — Bắt buộc để có “game chơi được” (Prototype/Alpha xương sống)
A1, A2, A3 (kéo line + phân bổ + combat)

B1, B2, B3 (map graph + unlock + vào trận)

C1, C2 (4 unit + spawn)

D1, D2 (tower + tài nguyên)

E1, E2 (vua + 2 skill)

G1 (nâng unit)

H1 (campaign tuyến tính)

I1 (UI cơ bản)

P1 — Làm game “đúng pillar và có chiều sâu”
A4, D3, E3, F1, F2, G2, H2, I2
P2/P3 — Để sau khi lõi ổn
F3, H3, I3, J1, J2 (và các mục Beta như PVP, map random…)