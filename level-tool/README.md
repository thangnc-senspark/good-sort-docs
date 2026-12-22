# Hướng dẫn dùng tool gen level — Goods Sort Level Lab

**URL:** https://sort.senspark.com/

Level Lab là tool web để **sinh, ghép, chơi thử, chấm độ khó, chọn sprite và đưa level lên game** (môi trường `test` / `prod`). Dữ liệu dùng chung cho cả team: mọi thay đổi lưu thẳng lên server, người khác mở tool sẽ thấy ngay.

> Trong mọi ảnh, **khung đỏ có số** đánh dấu phần đang nói tới; danh sách số ngay dưới ảnh giải thích từng phần.

![Level Lab — trang chính](images/01-level-lab.jpg)

1. **Môi trường** — chọn `test` hoặc `prod`; Level Lab hiển thị đúng các file level môi trường đó đang dùng.
2. **Tên người test** — ghi vào kết quả playtest.
3. **Các công cụ** — các bước của quy trình (xem mục 2).
4. **Đường cong độ khó** — mỗi cột là 1 level, cao = điểm bot; bấm cột để mở level.
5. **Khoảng level** hiển thị trên biểu đồ.
6. **Tab chính** — Playtest · Toàn cảnh · Pool · Xuất / nhập file.
7. **Chọn level** (◀ / ▶ / gõ số) và **phiên bản file**.
8. **Bàn chơi thử**.
9. **Tab con** của level đang mở.
10. **Thông số** — điểm bot, thông tin input và layout.

---

## Mục lục

1. [Khái niệm & quy ước tên file](#1-khái-niệm--quy-ước-tên-file)
2. [Quy trình tổng thể](#2-quy-trình-tổng-thể)
3. [Bước 1 — Shelf Generator: sinh shelf input](#3-bước-1--shelf-generator-sinh-shelf-input)
4. [Bước 2 — Shelf Input: kho input đã duyệt](#4-bước-2--shelf-input-kho-input-đã-duyệt)
5. [Bước 3 — Shelf Layout: bố cục kệ trên màn hình](#5-bước-3--shelf-layout-bố-cục-kệ-trên-màn-hình)
6. [Bước 4 — Level Generator: ghép hàng loạt ra CSV](#6-bước-4--level-generator-ghép-hàng-loạt-ra-csv)
7. [Bước 5 — Level Manager: import CSV thành file level](#7-bước-5--level-manager-import-csv-thành-file-level)
8. [Bước 6 — Level Lab: chơi thử, chấm điểm, chỉnh sửa](#8-bước-6--level-lab-chơi-thử-chấm-điểm-chỉnh-sửa)
9. [Chọn sprite cho từng item](#9-chọn-sprite-cho-từng-item)
10. [Bước 7 — Level Config: đưa level lên game](#10-bước-7--level-config-đưa-level-lên-game)
11. [Đọc chỉ số độ khó](#11-đọc-chỉ-số-độ-khó)
12. [Lưu ý & câu hỏi thường gặp](#12-lưu-ý--câu-hỏi-thường-gặp)

---

## 1. Khái niệm & quy ước tên file

Một level = **shelf input** (món nào nằm ở kệ / tầng nào) + **shelf layout** (kệ nằm ở đâu trên màn hình) + **concept / sprite** (món trông như thế nào).

| Khái niệm | Là gì | Tên file | Ví dụ |
|---|---|---|---|
| **Shelf input** | Dữ liệu món theo từng kệ / tầng, không có vị trí hiển thị | `{kệ thường}-{kệ đơn}-{số ID}-{version}.txt` | `10-0-45-1.txt` |
| **Shelf layout** | Vị trí các kệ trên lưới toạ độ | `{common slot}-{kệ đơn}-{H}-{V}-{version}.csv` | `15-0-1-0-1.csv` |
| **Layout drop** | Layout toàn kệ Drop (xếp theo cột) | `drop-{n}-{version}.csv` | `drop-4-1.csv` |
| **Level file** | Input + layout + concept + sprite + difficulty + timer, là file game đọc | `level{N}.{V}.json` | `level12.3.json` |
| **Level set (level config)** | Bảng "level N dùng file nào" | `{tên set}.json` | `default.json` |

Thuật ngữ:

- **ID (item id)** — mã số của một loại món trong input (1, 2, 3, …). Mỗi ID có đúng 3 món.
- **Concept** — bộ hình món (drinks, fruits, bakery, …). Một level có thể có một hoặc nhiều concept.
- **Sprite** — hình cụ thể cho một ID (ví dụ ID 1 = `Cola_Red`).

Các loại kệ:

- **Common (kệ thường)** — 3 ô / tầng, vừa lấy vừa đặt món được.
- **Single (kệ đơn)** — 1 ô / tầng, chỉ lấy món ra, không đặt vào.
- **Horizontal / Vertical (H / V)** — kệ chạy ngang / dọc. Trong tên layout, 1 kệ H tính là 5 common slot, 1 kệ V tính là 10.
- **Drop** — giống Common nhưng biến mất khi hết món, kệ phía trên trong cùng cột rơi xuống. *Game hiện chưa hỗ trợ Drop.*
- **Kệ khoá** — có `LockCount`, mở khoá dần mỗi khi có 1 lần match 3 món (ở bất kỳ kệ nào).

---

## 2. Quy trình tổng thể

```mermaid
flowchart LR
    A["Shelf Generator<br/>sinh input ứng viên"] -->|Save as Shelf Input| B["Shelf Input<br/>kho .txt đã duyệt"]
    U["Upload .txt / .zip"] --> B
    L["Shelf Layout<br/>vẽ / upload layout"] --> C
    B --> C["Level Generator<br/>ghép input + layout → CSV"]
    C -->|file CSV| D["Level Manager<br/>Import CSV → levelN.V.json"]
    D --> E["Level Lab<br/>chơi thử · chấm bot · sửa · chọn sprite"]
    E --> F["Level Config<br/>chọn file cho từng level → Apply"]
    F --> G(("Game test / prod"))
```

> Nếu chỉ cần **sửa một level đang có** (đổi món, đổi layout, chọn sprite…), bỏ qua bước 1–5: vào thẳng **Level Lab** (bước 6), sửa, lưu, rồi kiểm tra file trong **Level Config** (bước 7).

---

## 3. Bước 1 — Shelf Generator: sinh shelf input

Tab **Shelf Generator** (`/generator`). Mỗi lần sinh là một *operation*; kết quả mới là "ứng viên", phải duyệt và bấm **Save as Shelf Input** thì mới vào kho.

![Shelf Generator — danh sách operation](images/10-shelf-generator.jpg)

1. **Thống kê** tổng / đang chạy / xong / lỗi.
2. **Lọc** operation theo trạng thái.
3. **Upload Level** — đưa file `.txt` có sẵn vào.
4. **+ New Level** — mở form sinh mới.
5. Icon trên card: **Download** · **Level Editor** (👁) · **Delete** · **Clone Config** · **Details**.
6. **Lỗi khi sinh** — thường do cấu hình quá chật (xem mục 12).

### 3.1 Tạo operation

![Form Create New Level](images/11-new-level-form.jpg)

1. **Placer** — thuật toán xếp món: **V3 · Simulated play** (mô phỏng người chơi, lời giải dài hơn), **V2 · Token-based** (mặc định), **V1 · Backtracking** (bản cũ, thêm tham số W1/W2/W3).
2. **Kích thước bàn** — Common Shelves, Layers, Single Shelves, Group Item Amount.
3. **Số liệu tính sẵn** — Items (tổng món), Slots (tổng ô), **Fill** (% ô bị lấp), Pairs.
4. **Xếp món & solver** — Pair Rate, Min Empty Slots Layer 0, Max Solve Step, Max Attempts.
5. **Kệ khoá** — Locked Shelves, Lock Count Per Shelf.
6. **Generate Level** — tiến độ cập nhật realtime.

| Tham số | Ý nghĩa |
|---|---|
| **Common Shelves** | Số kệ thường |
| **Layers** | Số tầng mỗi kệ |
| **Single Shelves** | Số kệ đơn |
| **Group Item Amount** | Số nhóm món (mỗi nhóm = 3 món cùng ID) → chính là **số ID** |
| **Pair Rate** | Tỉ lệ nhóm có sẵn 1 cặp (2 món đứng cạnh nhau). Cao → dễ hơn |
| **Min Empty Slots Layer 0** | Số ô trống tối thiểu ở tầng trước (tầng 0). Quá ít ô trống dễ bế tắc |
| **Max Solve Step** | Giới hạn số bước của solver SMA* khi kiểm chứng level giải được |
| **Max Attempts** | Số lần xáo lại và thử lại khi placer bị kẹt |
| **Locked Shelves** | Số kệ bị khoá (tính từ kệ 0) |
| **Lock Count Per Shelf** | Bước khoá: kệ 0 cần 4 match, kệ 1 cần 8, … |
| **W1 / W2 / W3** *(chỉ V1)* | Tỉ lệ nhóm nằm trong 1 tầng / 2 tầng liền / cách ≤ 2 tầng. Tổng = 100% |

Fill càng gần 100% thì level càng chật, càng khó và dễ sinh thất bại.

### 3.2 Xem, chỉnh và duyệt input

Bấm **Level Editor** (👁) trên card đã **Completed**:

![Level Editor — chế độ xem](images/12-level-editor.jpg)

1. **Icons** — đổi hiển thị số ↔ hình món.
2. **View Data** — xem nội dung file.
3. **Play** — tự chơi thử.
4. **Edit Mode** — chuyển sang chế độ sửa.
5. **Chú giải màu** ô / kệ.
6. **Bảng món** — cột là kệ, hàng là tầng; tầng 0 (dưới cùng) là tầng trước. Bấm 1 món để tô sáng cả nhóm cùng ID.

![Level Editor — Edit Mode](images/13-edit-mode.jpg)

1. **Mở rộng / thu gọn input** — `+ Kệ thường`, `+ Kệ đơn`, `+ Tầng` / `− Tầng` (áp cho mọi kệ), `+ ID mới (3 món)`, `Xoá ID` (chọn 1 món của ID đó trước). Đổi số kệ / số ID thì chỉ lưu được thành file mới.
2. **Solver Parameters** — Max Steps, Timeout cho Test Solve.
3. **Undo / Reset**.
4. **Validate** (kiểm tra cấu trúc) / **Test Solve** (chạy solver xem giải được không).
5. **💾 Save as Shelf Input** — lưu vào kho; server tự đặt tên theo số kệ – kệ đơn – số ID và version kế tiếp.
6. **Đổi chỗ món** — bấm ô thứ nhất rồi ô thứ hai (kể cả ô trống).

---

## 4. Bước 2 — Shelf Input: kho input đã duyệt

Tab **Shelf Input** (`/shelf-input`).

![Shelf Input](images/14-shelf-input.jpg)

1. **Upload .txt / .zip** — nhiều file một lúc. Server **không ghi đè**: file trùng nội dung được dùng lại, trùng tên khác nội dung thành version kế tiếp.
2. **Tìm theo tên**, ví dụ `11-2-33`.
3. **Bấm 1 dòng** để mở và chỉnh, rồi **Save** (ghi đè — ảnh hưởng mọi level dùng input này) hoặc **Save as new**.
4. **Difficulty** — lấy từ điểm bot chấm trong Level Lab (*Chưa chấm* nếu chưa chạy bot).
5. ⧉ nhân bản / ✕ xoá.

---

## 5. Bước 3 — Shelf Layout: bố cục kệ trên màn hình

Tab **Shelf Layout** (`/shelf-layout`).

![Shelf Layout](images/15-shelf-layout.jpg)

1. **Upload JSON / ZIP** — layout xuất từ Unity (`.json`) hoặc `.csv`, không ghi đè.
2. **+ New** — vẽ layout mới.
3. **Tìm theo tên**.
4. **Bấm 1 dòng** để mở trình sửa.

![Edit Layout](images/16-layout-editor.jpg)

1. **Thêm kệ** — + Common / + Single / + Horizontal / + Vertical / + Drop.
2. **Đếm kệ & tên file** sẽ lưu (ví dụ `15-0-1-0-[version].csv`).
3. **Zoom** − / + / Fit.
4. **Kéo thả kệ** trên lưới toạ độ.
5. **Phím tắt** — `⌘Z` undo, `⌘⇧Z` redo, `Shift + kéo` khoá 1 trục, kéo trên nền để chọn nhiều, `⌘A` chọn tất cả.
6. **Save**.

> Một input chỉ ghép được với layout **cùng số kệ thường và kệ đơn**, ví dụ input `4-0-…` cần layout `4-0-…`.

---

## 6. Bước 4 — Level Generator: ghép hàng loạt ra CSV

Tab **Level Generator** (`/level-batch-generator`) tự chọn cặp input + layout cho một dải level theo đường cong độ khó. **Bước này chỉ tạo bảng kế hoạch và file CSV, chưa ghi gì lên server.**

![Level Batch Generator](images/17-level-generator.jpg)

1. **Dải level** — From / To.
2. **Pattern độ khó** cho mỗi khối 5 level: A (E→M→H→M→SH), B (E→M→M→H→SH), C (M→E→H→M→SH), D (M→E→M→H→SH), hoặc **Random**.
3. **Tỉ lệ loại layout** — Normal (chỉ kệ thường) / Horizontal / Vertical / Single. **Tổng phải = 100%**.
4. **Timer theo độ khó** (giây, mặc định 100 / 200 / 300 / 500).
5. **Concept** — không chọn = random.
6. **🎲 Generate**.

![Kết quả Level Generator](images/18-level-generator-result.jpg)

1. **Thống kê** số level theo độ khó.
2. **⬇ Tải về CSV** (`levels_{from}_{to}.csv`).
3. **Bảng kế hoạch** — level, difficulty, input, layout, concept, time.
4. **Noti** — dòng tô vàng cần xem lại (ví dụ *ERROR: No valid pair found*).

Có thể sửa CSV bằng Excel / Google Sheet trước khi import. Cột: `level,difficulty,shelfInputId,layoutId,concept,notify,time`.

---

## 7. Bước 5 — Level Manager: import CSV thành file level

Tab **Level Manager** (`/manager`) liệt kê **mọi file level trên server**.

![Level Manager](images/19-level-manager.jpg)

1. **↑ Import CSV** → chọn file CSV ở bước 4 → xem trước → **↑ Import N level**. Mỗi dòng ghép input + layout thành `levelN.V.json`; trạng thái ✓ tạo mới, ↑ cập nhật, ✕ lỗi (rê chuột xem lý do). Có nút tải CSV các dòng lỗi để sửa và import lại.
2. **+ New** — tạo 1 level thủ công.
3. **Tìm** theo số level hoặc tên file.
4. **Bộ lọc** — số kệ, H/V, số ID, concept, difficulty.
5. **Bấm 1 dòng** để mở và sửa level.
6. **Layout / Input** level đang dùng (bấm để mở file đó).

Màn hình sửa một level:

![Level Manager — sửa level](images/22-manager-edit-level.jpg)

1. **Concept** của level.
2. **Difficulty**.
3. **Change layout / Change input**.
4. **Shuffle** — hoán đổi ngẫu nhiên dữ liệu giữa các kệ cùng loại (vị trí kệ trên màn hình giữ nguyên).
5. **💾 Update level** — lưu (gồm cả sprite đã chọn, xem mục 9.2).
6. **Bản đồ kệ** — bấm kệ để xem vị trí; bấm các tầng để đổi chỗ tầng cho nhau.

> **Quan trọng:** tạo / import level **không** tự đưa level vào game. Phải sang **Level Config** (bước 7) chọn file đó rồi Apply.

---

## 8. Bước 6 — Level Lab: chơi thử, chấm điểm, chỉnh sửa

Tab **Level Lab** (trang chủ `/`). Chọn **Môi trường** và điền **Tên người test** trước khi dùng (ảnh ở đầu tài liệu).

### 8.1 Tab Playtest

Bên trái là **bàn chơi**: bấm 1 món rồi bấm ô trống ở kệ khác. Ô mờ phía trên là tầng kế tiếp, số ở góc là số tầng còn lại. **Bot chơi** / **Bot đi 1 nước** để xem bot giải; **Hoàn tác**, **Chơi lại**; **Ghi kết quả** để lưu ván vừa chơi.

Bên phải có 7 tab con: **Thông số** · **Mô phỏng** · **Sửa input** · **Layout** · **Concept** (chọn sprite — mục 9) · **Quản lý & playtest** · **Logs** (lịch sử thay đổi của level).

**Mô phỏng**

Cho bot chơi level đang mở nhiều trận để xem **tỉ lệ thắng** và **khi thua thì đã ăn được bao nhiêu % món** (progress at fail, P5 → P95).

![Mô phỏng](images/23-mo-phong.jpg)

1. **Level cần kiểm tra** và phiên bản file. Đổi ở đây thì bàn chơi bên trái đổi theo.
2. **Số trận bot chơi** — bấm 200 / 1.000 / 5.000 hoặc tự nhập (tối đa 50.000). Nên dùng 1.000 trở lên; càng nhiều trận, số càng ổn định.
3. **Loại bot** — *Bot giỏi* hoặc *Bot người mới* (xem bảng dưới).
4. **Swap** — cho bot đổi chỗ 2 món như game từ bản 1.9.6. Mặc định bật.
5. **Tỉ lệ đi bừa** — bao nhiêu % số nước bot chọn ngẫu nhiên. 0 = luôn đi theo cách của bot, 100 = đi bừa mọi nước. **Thường thì số càng cao, bot càng kém**, nhưng có level bot ở 0% lại thua nhiều hơn vì ván nào cũng kẹt đúng một chỗ.
6. **Chạy** — khi đang chạy, nút này thành **Dừng**. Vẫn chơi tay hoặc mở level khác được. Bấm Dừng thì bỏ lần chạy đó, kết quả cũ giữ nguyên.
7. **Kết quả** — số trận thắng, thua, tỉ lệ thắng (kèm sai số), progress trung bình khi thua. Dòng ngay dưới cho biết **lý do thua**: *hết chỗ* (không còn cách tạo match) hoặc *đi vòng* (đi mãi mà không có match nào).
8. **Ván thua dừng ở đâu** — mỗi cột là một khoảng 5% progress. Cột cao nhất là chỗ bot hay kẹt nhất.
9. **P5 … P95** — chỉ tính các ván thua. Ví dụ P5 = 22% nghĩa là 5% ván thua dừng ở mức 22% trở xuống. **Copy hàng số** copy progress trung bình rồi P5 → P95, dán thẳng vào Google Sheet.

| | Bot giỏi | Bot người mới |
|---|---|---|
| **Cách chơi** | Ghép bộ 3, gom món đã lộ đủ 3, tính xem nên mở kệ nào | Chỉ nhìn món đang lộ: ghép bộ 3, không được thì ghép đôi, không có nữa thì đi bừa |
| **Nhìn tầng dưới** | 1 tầng kế tiếp | Không |
| **Tính là đi vòng** | Hơn 60 nước liền không match | Hơn 80 nước liền không match |
| **Hợp để** | Tìm điểm nghẽn của level | Xem người chơi mới thường dừng ở đâu |

Lưu kết quả:

- Kết quả của file level được **lưu lên server**, cả team cùng thấy, kèm cấu hình, người chạy và thời điểm. Muốn thấy kết quả người khác vừa chạy thì tải lại trang.
- Mỗi file level **chỉ giữ lần chạy gần nhất**, người chạy sau ghi đè người trước.
- Đang mở **bản nháp** hoặc **cặp chơi thử từ Pool**: kết quả chỉ hiện trên máy bạn, không lưu.
- Báo *Level đã sửa sau lần chạy này* nghĩa là số đang hiện là của bản cũ, cần chạy lại.
- Dưới 20 ván thua thì tool không hiện P5 → P95 vì chưa đủ dữ liệu. Tăng số trận rồi chạy lại.

**Sửa input**

![Sửa input](images/03-sua-input.jpg)

1. **Đổi input** cho level (chỉ hiện input cùng số kệ với layout).
2. **Kiểm tra tự động** — mỗi ID đúng 3 món, không tầng nào có sẵn 3 món giống, số ô trống tầng trước, còn đường thắng lúc bắt đầu…
3. **Đổi chỗ món** — bấm 2 ô.
4. **Khoá** của từng kệ.
5. **+ tầng / − tầng / Xoá kệ**.
6. **Hoàn tác sửa / Bỏ bản nháp**.
7. **Mở rộng / thu gọn** — thêm kệ thường, kệ đơn, thêm / xoá ID. Thêm / bớt kệ thì phải chọn layout khớp ở tab Layout.

Lưu bằng **Lưu** (cùng tên — sửa file input đó và **mọi level đang dùng nó**) hoặc **Lưu thành file mới**. Sau khi sửa nhớ **Chấm lại độ khó**.

**Layout**

![Layout](images/04-layout.jpg)

1. **Xuất JSON upload / Xuất level JSON / Mở trình sửa layout**.
2. **Tạo layout Drop** — chia số kệ vào 3 cột rồi *Tạo layout và gán cho level*.
3. **Danh sách layout cùng số kệ** — bấm để chơi thử ngay trên bàn, lưu để gán cho level.
4. **Tìm layout** theo tên, kiểu bố cục.

**Quản lý & playtest**

![Quản lý & playtest](images/05-quan-ly.jpg)

1. **Nhãn mục tiêu** — Easy / Medium / Hard / SuperHard (*đề xuất* = nhãn bot đề nghị).
2. **Timer** — nhập rồi **Lưu**. Gợi ý = thời gian ước tính × hệ số nhãn (E 1,8 · M 1,6 · H 1,35 · S 1,2), ×1,1 nếu có kệ H/V, làm tròn lên 15 giây, trong khoảng 03:30–06:30; L1–10 giữ 05:00.
3. **Ghi chú kế hoạch**.
4. **Trạng thái review** — Chưa test / Đạt / Cần sửa.
5. **Ghi chú playtest** + Lưu ghi chú.
6. **Ghi kết quả ván này**.
7. **Bot chơi / Ghi kết quả** trên bàn chơi.

### 8.2 Tab Toàn cảnh

![Toàn cảnh](images/06-toan-canh.jpg)

1. **Lọc nhãn**. 2. **Lọc loại kệ**. 3. **Lọc trạng thái**.
4. **Thẻ level** — layout thu nhỏ, tên layout / input, điểm, timer, % kẹt 15%. Bấm để mở ở Playtest.

### 8.3 Tab Pool

![Pool](images/07-pool.jpg)

1. **Shelf input / Shelf layout**.
2. **Bộ lọc** — Common / Single / nhãn / nguồn / trạng thái.
3. **Chấm N input chưa có điểm** — bot chấm hàng loạt.
4. **Xuất / nhập tab Pool (.xlsx)** — đồng bộ với file quản lý trên Google Sheet.
5. **Bảng** — bấm 1 dòng để xem chi tiết.
6. **Chi tiết + Chơi thử** input đó trên bàn.

### 8.4 Tab Xuất / nhập file

![Xuất / nhập file](images/08-xuat-nhap.jpg)

1. **File quản lý .xlsx** — tab *500 levels*, *Pool input*, *Pool layout*. *Giữ công thức* để dán lại Google Sheet; *Chỉ giá trị* để mở bằng Excel.
2. **Level JSON** — xuất file level đang dùng cho dải L…–L… (nhiều level thành `.zip`); đặt timer hàng loạt.
3. **Gói bản sửa .zip** — input, layout, level JSON đã sửa, level config, kết quả playtest; gửi cho dev / client.
4. **File lẻ** — Level Config (.csv), Kết quả playtest (.csv), một input / layout đã sửa.
5. **Nhập file** — nhiều `.txt` / layout `.json`, hoặc dán nội dung 1 input.
6. **Sao lưu** dữ liệu tool (trạng thái, ghi chú, playtest, điểm bot). Nhập sao lưu sẽ **thay** dữ liệu Level Lab hiện tại.

---

## 9. Chọn sprite cho từng item

Mặc định game **random** hình cho các ID trong concept của level. Muốn cố định "ID nào là hình nào" (ví dụ ID 1 luôn là lon Cola đỏ) thì chọn sprite cho từng ID. Kết quả lưu vào trường `items` của file level JSON (`items[id - 1]` = tên sprite).

**Quy tắc** (sai thì game bỏ qua lựa chọn và random như cũ):

- Sprite chỉ lấy từ **các concept đã chọn** của level — game không tải atlas nào khác.
- Phải chọn **đủ mọi ID**, và **mỗi ID một sprite khác nhau**.
- Bỏ trống hết = game random như cũ.
- Level chưa chọn concept sẽ ghi `[0] default`; concept không có atlas thì game dùng `1·fruits`.

### 9.1 Trong Level Lab (tab con Concept)

![Chọn sprite — Level Lab](images/09-concept-sprite.jpg)

1. Mở level ở **Playtest** → tab con **Concept**.
2. **Chọn concept** — bấm để bật / tắt (lưu ngay vào level JSON). Có thể chọn nhiều concept.
3. **Lưới ID** — mỗi ô là 1 ID; bấm để chọn ID cần gán (ô đang chọn có viền sáng). Ô có hình = đã gán, `?` = chưa gán; dấu × để bỏ sprite của ID đó.
4. **Lưu** · **Bỏ thay đổi** · **Điền ngẫu nhiên id trống** (gán sprite chưa dùng cho các ID còn trống) · **Bỏ chọn hết (random)**. Nút **Lưu** chỉ bật khi đã đủ mọi ID; nếu thiếu, bên cạnh báo *Còn N id chưa chọn sprite*.
5. **Kho sprite** của concept — bấm 1 hình để gán cho ID đang chọn; tool tự nhảy sang ID trống tiếp theo. Hình đã dùng bị mờ và có số ID ở góc; bấm lại vào hình đó sẽ chuyển nó sang ID đang chọn.
6. **Bàn chơi** hiển thị ngay sprite đã chọn (kể cả khi chưa lưu) để xem trước.
7. **Bộ đếm** số ID đã có sprite (ví dụ `3/28 id`).

Cách làm nhanh: chọn concept → **Điền ngẫu nhiên id trống** → đổi lại vài ID muốn cố định → **Lưu**.

> Tab Concept sửa **file level đang lưu** (ví dụ `level10.3.json`). Nếu đang chơi thử bản nháp input / layout chưa lưu, tool sẽ cảnh báo.

### 9.2 Trong Level Manager

Khi mở một level ở **Level Manager** (mục 7), kéo xuống cuối sẽ có khung **🎨 Item sprites** hoạt động giống hệt:

![Chọn sprite — Level Manager](images/21-manager-sprite.jpg)

1. **Hiện sprite trên bàn** — bật để bảng món hiển thị hình thay cho số.
2. **Bộ đếm** ID đã có sprite.
3. **Lưới ID** — bấm để chọn ID.
4. **Điền ngẫu nhiên id trống** / **Bỏ chọn hết (random)**.
5. **Tìm sprite** theo tên.
6. **Kho sprite** — bấm để gán cho ID đang chọn.

Concept chọn ở ô **Concept** phía trên (ảnh mục 7, số 1). Sprite được lưu cùng level khi bấm **💾 Update level**.

---

## 10. Bước 7 — Level Config: đưa level lên game

Tab **Level Config** (`/level-config`). Một **level set** là bảng `level → file`. Mỗi môi trường có đúng 1 set đang live.

![Level Config](images/20-level-config.jpg)

1. **Danh sách level set** — nhãn **LIVE TEST** / **LIVE PROD** là set đang chạy. **+ New** / **Upload JSON** để tạo set.
2. **Set đang live** ở test và prod.
3. **Rename · Duplicate · Download · Delete** (không xoá được set đang live). Muốn thử mà không đụng set live: **Duplicate** rồi sửa bản sao.
4. **Save** · **Fill default** (thêm level còn thiếu, lấy version thấp nhất trên server).
5. **Apply to Test / Apply to Prod** — copy set này thành config live. **Game chỉ đổi level khi bấm Apply.**
6. **Version** — chọn file cho từng level; cột Status báo OK nếu file tồn tại.

> Khuyến nghị: luôn **Apply to Test**, kiểm tra trên bản game test, rồi mới **Apply to Prod**.

---

## 11. Đọc chỉ số độ khó

Bot chấm mỗi level bằng cách chơi nhiều ván (bot cẩn thận + bot có 10% nước ngẫu nhiên + bot "người mới"), ra **điểm** và **nhãn**:

| Nhãn | Điểm bot |
|---|---|
| Easy | ≤ 17 |
| Medium | 18 – 71 |
| Hard | 72 – 115 |
| SuperHard | > 115 |

| Chỉ số kẹt | Ý nghĩa | Ngưỡng cần chú ý |
|---|---|---|
| **0%** (bot cẩn thận) | Bot chơi tốt vẫn kẹt | ≥ 30% → level có bẫy |
| **10%** (10% nước ngẫu nhiên) | Người chơi lỡ vài nước | ≥ 30% → cần SOS |
| **15%** (bot người mới) | Người chơi mới | < 2% an toàn · 2–8% có thể chững · 8–20% chững nhiều · ≥ 20% rất hay kẹt |

Ngoài ra: **Thời gian ước tính**, **Nước thắng bot**, **Độ phức tạp layout**. Badge *Chưa chấm lại sau khi sửa* nghĩa là điểm đang hiển thị là của bản trước — bấm chấm lại.

**So với tab Mô phỏng** (mục 8.1): các tỉ lệ kẹt ở trên được đo khi bot **không swap**. Muốn ra số tương đương trong Mô phỏng thì **tắt Swap** và chọn:

| Chỉ số kẹt | Cấu hình trong Mô phỏng |
|---|---|
| **0%** | Bot giỏi, 0% đi bừa |
| **10%** | Bot giỏi, 10% đi bừa |
| **15%** | **Bot người mới**, 15% đi bừa (không phải Bot giỏi 15%) |

Hai bên vẫn lệch nhau chút ít vì bot có yếu tố ngẫu nhiên.

---

## 12. Lưu ý & câu hỏi thường gặp

- **Mô phỏng: bật Swap mà bot thua nhiều hơn?** Có thể xảy ra ở một số level, thường do cách bot chọn nước chứ chưa chắc level khó. Chạy thêm một lần tắt Swap để so.
- **Mô phỏng: số khác dashboard người chơi thật?** Bot không thua vì hết giờ hay bỏ cuộc, còn người chơi thì có. Nên dùng để so các level hoặc các phiên bản với nhau.
- **Mô phỏng chạy lâu?** Level nhiều kệ và Bot người mới tốn thời gian hơn. Giảm số trận, hoặc cứ để chạy rồi làm việc khác trong tab đó; đóng hoặc tải lại trang thì lần chạy bị mất.
- **Sửa input "cùng tên" ảnh hưởng nhiều level.** Chỉ muốn sửa cho 1 level thì chọn **Lưu thành file mới**.
- **Không ghi đè được khi đổi số kệ / số ID** — tên file input gắn với các con số này.
- **Tạo level xong nhưng game không thấy?** Chưa chọn file trong Level Config hoặc chưa bấm **Apply**.
- **Chọn sprite rồi mà game vẫn random?** Kiểm tra đã đủ mọi ID chưa, có ID nào trùng sprite không, và sprite có thuộc concept của level không. Tab Concept báo lỗi màu đỏ nếu bản đang lưu không hợp lệ.
- **Đổi concept sau khi đã chọn sprite** — sprite không thuộc concept mới sẽ không hợp lệ; chọn lại hoặc *Điền ngẫu nhiên id trống*.
- **Game hiện bỏ qua timer, difficulty và chưa hỗ trợ kệ Drop** — các trường này vẫn được lưu để dùng sau.
- **Level Generator báo "No valid pair found"** — kho thiếu input / layout phù hợp. Thêm input / layout, đổi tỉ lệ layout type, hoặc tự điền tay vào CSV.
- **Shelf Generator báo Failed** — cấu hình quá chật (Fill cao, quá nhiều kệ khoá). Giảm số ID / kệ khoá hoặc tăng số tầng, rồi Clone Config và sinh lại.
- **Hỏi nhanh qua Claude** — team có MCP *level-lab* (chỉ đọc) để hỏi kiểu "level 120 trên prod dùng file nào", "level nào kẹt 15% ≥ 20%", "audit trước khi release". Mọi thay đổi vẫn làm trên web.
