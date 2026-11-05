# Lưu các bước của một lượt chơi level — `POST /gsort/level/play_log`

**File:** `httpHandler/level/SaveLevelPlayLogHandler.kt`
**Giao thức:** HTTP thuần (không qua WebSocket envelope `rid`/`cmd`)
**Xác thực:** Có — Bearer token, vai trò `GAME_CLIENT`
**Mô tả:** Client gửi **một lần khi level kết thúc** (thắng hoặc thua) toàn bộ các bước của lượt chơi đó. Mỗi request = một dòng mới trong bảng `level_play_log`.

---

## Request

```http
POST /gsort/level/play_log HTTP/1.1
Authorization: Bearer <game_client_token>
Content-Type: application/json

{
  "uid": "3f2a9c1e-7b4d-4e8a-9c0f-1a2b3c4d5e6f",
  "level": 12,
  "version": "1.8.5",
  "data": [
    { "t": 0, "from": 1, "to": 2 },
    { "t": 1, "from": 3, "to": 1 }
  ]
}
```

### Player là ai

`uid` trong body là id **đã hash** mà client nhận lúc login (`HashIdGeneratorV2`, dạng UUID); server decode ra `uid` số rồi lưu. Có thể không gửi (bỏ trường, `null` hoặc `""`) — khi đó dòng được lưu với `uid = null`. Server **không** kiểm tra `uid` có tồn tại trong `accounts` hay không.

### Request Body

| Trường | Kiểu | Bắt buộc | Mô tả |
|--------|------|:--------:|-------|
| `uid` | `String?` | Không | Id đã hash từ login (`HashIdGeneratorV2`). Gửi mà không decode được → `400` |
| `level` | `Int` | Có | Số level, `> 0` |
| `version` | `String` | Có | App version của client, ví dụ `"1.8.5"`. Không rỗng, tối đa 32 ký tự |
| `data` | `Array` | Có | Danh sách các bước, không rỗng. Server lưu nguyên dạng (jsonb), **không** diễn giải nội dung từng bước |

Body tối đa ~1 MB.

---

## Response

### Thành công — `200 OK`

Body rỗng.

### Lỗi có thể xảy ra

| Status | errorCode | Tình huống |
|:------:|-----------|------------|
| `400 Bad Request` | `2` (`INVALID_REQUEST_DATA`) | `uid` gửi lên không decode được; body rỗng, quá lớn hoặc không parse được; thiếu trường; `level <= 0`; `version` rỗng hoặc dài quá 32; `data` rỗng hoặc không phải mảng |
| `401 Unauthorized` | `UNAUTHORIZED` | Thiếu header `Authorization`, hoặc token không hợp lệ/hết hạn |
| `403 Forbidden` | `FORBIDDEN` | Token hợp lệ nhưng không thuộc vai trò `GAME_CLIENT` |
| `500 Internal Server Error` | `1` (`GENERAL_ERROR`) | Lỗi hệ thống (ví dụ DB) |

---

## Ghi chú

- Bảng: `level_play_log (id, uid, level, version, data jsonb, created_at)` — `database/tables/level_play_log.sql`, migration `database/migrations/009.sql` (chạy tay).
- Không idempotent: client retry sau khi request thực ra đã thành công sẽ tạo một dòng trùng.
- `uid` không có FK tới `accounts`: xoá account **không** xoá các lượt chơi của account đó.
