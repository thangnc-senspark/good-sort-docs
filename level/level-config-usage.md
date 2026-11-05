# Hướng dẫn sử dụng hệ thống Level Config

**Địa chỉ truy cập:** https://sort.senspark.com/level-config

---

## 1. Nguyên tắc cốt lõi

Hệ thống vận hành theo nguyên tắc **bất biến (immutability)**: dữ liệu đã phát hành thì không được sửa.
Nhờ vậy app luôn ổn định và mọi thay đổi đều truy vết được.

| # | Nguyên tắc | Nội dung |
|---|---|---|
| 1 | **Khóa phiên bản đã release** | Mọi Level Config nằm trong một Level Set đã release chuyển sang **Read-Only**. Tuyệt đối không sửa trực tiếp. |
| 2 | **Cập nhật bằng cách tạo mới** | Muốn chỉnh một màn chơi thì tạo **phiên bản config mới** (ví dụ `level1.1.json` → `level1.2.json`), không ghi đè file cũ. |
| 3 | **Luôn rollback được** | File config cũ được giữ nguyên, nên có thể quay về phiên bản trước bất cứ lúc nào. |
| 4 | **Mỗi release có Level Set riêng** | Mỗi bản app mới có thay đổi về level **bắt buộc** đi kèm một Level Set mới. |

### Vì sao không được sửa file đã release?

Nếu sửa thẳng `level1.1.json`:

- Không so sánh được sự thay đổi giữa 2 phiên bản level.
- Không còn bản gốc để rollback.
- Replay play log của level đó sẽ báo warning, vì replay cần đúng file mà người chơi đã chơi

---

## 2. Khái niệm và quy tắc đặt tên

| Khái niệm | Định nghĩa | Quy tắc đặt tên | Ví dụ |
|---|---|---|---|
| **Level Config** | File dữ liệu chi tiết của **một** màn chơi ở **một** phiên bản cụ thể | `level<Level_ID>.<Version_Config>.json` | `level1.1.json`, `level1.2.json` |
| **Level Set** | Danh sách gom toàn bộ Level Config áp dụng cho một bản phát hành. Mỗi level trỏ tới đúng một file config. | `Set_v<App_Version>` | `Set_v1.9.0`, `Set_v1.9.1` |


Lưu ý:

- `Version_Config` là số thứ tự phiên bản **của riêng level đó** và **không liên quan** đến version app.
  `level2.1.json` có thể dùng suốt từ `v1.9.0` đến `v2.3.0` nếu level 2 không đổi.
- Version config chỉ tăng, không tái sử dụng số cũ, kể cả khi bản cũ đã bỏ.

---

## 3. Quy trình vận hành

```
[Level Config mới] ──▶ [Gom vào Level Set mới] ──▶ [Gắn với Release Version] ──▶ [Khóa Read-Only]
```

### 3.1. Thiết lập ban đầu (Release v1.9.0)

1. Truy cập https://sort.senspark.com/level-config.
2. Tạo file config cho từng level:
   - Level 1: `level1.1.json`
   - Level 2: `level2.1.json`
3. Tạo Level Set mới tên `Set_v1.9.0`, thêm `level1.1.json` và `level2.1.json` vào set.
4. Gắn `Set_v1.9.0` với bản Release `v1.9.0`.
5. Sau khi release, mọi config thuộc `Set_v1.9.0` bị **khóa chỉnh sửa**.

### 3.2. Cập nhật level cho release mới (Release v1.9.1)

Ví dụ: cần chỉnh nội dung hoặc độ khó của Level 1 cho bản `v1.9.1`.

**Bước 1: Tạo Level Config mới**
- **Không** sửa `level1.1.json` vì `v1.9.0` vẫn đang dùng file này.
- Nhân bản `level1.1.json` thành `level1.2.json` (hoặc tạo mới), rồi chỉnh thông số trên `level1.2.json`.

**Bước 2: Tạo Level Set mới**
- Tạo Level Set `Set_v1.9.1`.

**Bước 3: Gom level vào set mới**

| Level | `Set_v1.9.0` | `Set_v1.9.1` | Ghi chú |
|---|---|---|---|
| Level 1 | `level1.1.json` | `level1.2.json` | Có thay đổi, trỏ tới file mới |
| Level 2 | `level2.1.json` | `level2.1.json` | Không đổi, giữ nguyên file cũ |

**Bước 4: Release v1.9.1**
- Gắn `Set_v1.9.1` với bản phát hành `v1.9.1` và release server test để kiểm tra trước, sau khi release mới apply set `Set_v1.9.1` vào production


### 3.3. Rollback

Khi phát hiện `level1.2.json` có lỗi sau khi release `v1.9.1`, có hai cách tùy mức độ:

- **Quay về bản cũ:** tạo Level Set mới (ví dụ `Set_v1.9.2`) trỏ Level 1 về lại `level1.1.json`.
- **Sửa lỗi:** tạo `level1.3.json` đã sửa, rồi đưa vào Level Set mới.

Trong cả hai trường hợp, **không** sửa `Set_v1.9.1` hay `level1.2.json`. Hai bản này giữ nguyên làm lịch sử.

---

## 4. Kiểm tra ở level set ở game
Trong game sẽ có cheat kiểm tra level set: Cheat > Level > Show level set
