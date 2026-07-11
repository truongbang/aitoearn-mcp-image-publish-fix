# AiToEarn: Fix `Publish content validation failed` khi đăng bài KÈM ẢNH (API / MCP)

> Khắc phục lỗi `Publish content validation failed` (tiếng Trung: `发布内容校验失败`) khi đăng bài **có ảnh** qua AiToEarn API / MCP tool `createChannelPublishFlow`, trong khi bài **chỉ có chữ** vẫn đăng bình thường.
>
> Repo sản phẩm gốc: https://github.com/yikart/AiToEarn
> Tài liệu này viết cho cả người dùng lẫn AI agent (Claude, ...) đọc để tự sửa.

**Keywords:** aitoearn, aitoearn.ai, MCP, createChannelPublishFlow, "Publish content validation failed", "invalid URL", 无效URL, image publish, Facebook, Instagram, content.media, assets.aitoearn.ai, createMedia.

---

## TL;DR (cách fix nhanh)

Backend AiToEarn **tự tải ảnh về từ URL bạn đưa** rồi kiểm tra (probe + validate). Nó thường **không tải được ảnh từ host ngoài** (catbox, imgbb, uguu, 0x0...) hoặc ảnh sai định dạng, nên báo lỗi chung chung `Publish content validation failed`. Bài chỉ-chữ không có bước tải ảnh nên luôn qua.

**Cách chắc ăn nhất: đưa ảnh lên CDN của chính AiToEarn rồi dùng URL đầy đủ đó.**

1. `createMedia` → AiToEarn tự kéo ảnh về CDN riêng của nó.
2. `listMedia` → lấy đường dẫn tương đối, ghép thành URL đầy đủ: `https://assets.aitoearn.ai/<path>`.
3. `createChannelPublishFlow` với `content.media[].url` = URL CDN đầy đủ đó.
4. Khi đăng **Facebook**: **bỏ hết hashtag** (AiToEarn biến `#hashtag` trong caption thành "topics", mà Facebook không hỗ trợ topics → cũng gây fail).

---

## Triệu chứng

- Đăng **chỉ chữ** lên Facebook/Instagram qua `createChannelPublishFlow`: **THÀNH CÔNG**.
- Đăng **kèm ảnh** (`content.media = [{ "url": "https://..." }]`): luôn lỗi:
  ```
  Publish content validation failed
  ```
- Thử ảnh trên catbox / uguu.se / imgbb (i.ibb.co) đều lỗi y hệt.
- Nếu bỏ đường dẫn tương đối (từ `createMedia`/`listMedia`) vào `content.media[].url` thì lỗi khác:
  ```
  MCP error -32602: Invalid parameters: ... "无效URL" (invalid URL)
  ```

---

## Nguyên nhân gốc (đọc từ mã nguồn `yikart/AiToEarn`)

Khi payload có `content.media`, backend chạy chuỗi kiểm tra ảnh **trước khi đăng**. Bất kỳ bước nào sinh "issue" thì gom lại và ném `ChannelPublishValidationFailed` = "Publish content validation failed".

Chuỗi xử lý (trong `PublishFlowService.createFlow`):
1. **Tải ảnh về để probe**: gọi HTTP `HEAD` rồi `GET` tải toàn bộ file, dùng thư viện `image-size` đọc kích thước. HTTP client là `axios` với **User-Agent mặc định `axios/x.y.z`**, KHÔNG giả trình duyệt.
2. **Validate nội dung**: mode / số lượng media / độ dài caption.
3. **Validate theo nền tảng**: rule riêng của Facebook, Instagram...
4. **Validate media**: probe lại + kiểm định dạng, dung lượng, tỉ lệ khung.

Có **2 lỗi khác nhau**:

### Lỗi A: `invalid URL` / `无效URL`
Schema bắt `content.media[].url` phải là URL `http(s)` tuyệt đối (`z.httpUrl()`). Đường dẫn tương đối kiểu `"<userId>/user/media/202607/xxx.jpg"` (do `createMedia`/`listMedia` trả về) **không phải URL đầy đủ** nên bị chặn ngay ở tầng schema.

### Lỗi B: `Publish content validation failed`
URL đầy đủ (imgbb/uguu/catbox) qua được schema nhưng **chết ở bước tải + probe ảnh**. Nguyên nhân thực tế, xếp theo khả năng:

1. **Server AiToEarn không tải được ảnh từ host thứ ba.**
   - catbox.moe có lúc hỏng, trả file **0 byte** (upload xong nhưng `Content-Length: 0`).
   - imgbb / uguu / nhiều host free **chặn bot / chặn User-Agent lạ (`axios/...`) / chặn IP datacenter / chặn request `HEAD`**. Bạn `curl` bằng UA trình duyệt thì tải được, nhưng server AiToEarn (UA `axios`) thì không → probe fail → issue `InvalidUrl` → "content validation failed".
2. **Sai định dạng theo nền tảng** (xem phần ràng buộc bên dưới). Ví dụ ảnh `webp` sẽ bị Facebook từ chối; Instagram chỉ nhận `jpg/jpeg`.

### Vì sao đăng qua giao diện WEB thì được ảnh
Web upload ảnh **thẳng vào storage riêng của AiToEarn** (S3/R2/OSS), tự convert sang JPEG trước khi upload, rồi publish bằng **URL CDN của chính AiToEarn** (`https://assets.aitoearn.ai/...`). Server AiToEarn luôn tải được ảnh của chính nó, nên không dính lỗi B.

### Lưu ý về `context.materialId`
`materialId` **KHÔNG gắn ảnh vào bài**. Trong code, nó chỉ được lưu vào record để tham chiếu, không dùng để nạp media. Nên "URL ngoài + materialId" vẫn fail. Phải dùng `content.media[].url` với URL mà server tải được.

---

## Ràng buộc ảnh theo nền tảng (rất quan trọng)

| Nền tảng | Định dạng nhận | Ràng buộc khác |
|----------|----------------|----------------|
| **Facebook** (`content_category: "post"`) | jpg, jpeg, png, gif, bmp, tiff. **KHÔNG nhận webp** | Với "post" thì không đòi thêm cover |
| **Instagram** (`media_type: "IMAGE"`) | **CHỈ jpg / jpeg** (png, webp, gif đều bị loại) | Ảnh ≤ 8 MB; **tỉ lệ khung (rộng/cao) trong khoảng 0.8 đến 1.91**. Kích thước chuẩn: 1080x1350 (4:5) hoặc 1080x1080 (1:1) |

Nếu định đăng cả FB lẫn IG cùng một ảnh: dùng **JPEG, tỉ lệ 4:5 (vd 1080x1350), dưới 8MB**. Đây là mẫu số chung an toàn.

---

## Cách fix chi tiết (theo từng bước, dùng MCP tool)

### Bước 0: chuẩn bị ảnh
- Convert sang **JPEG** (đừng dùng PNG cho Instagram, đừng dùng WebP cho cả hai).
- Với Instagram, resize về tỉ lệ 4:5, ví dụ **1080x1350**, dung lượng < 8MB.

### Bước 1: nạp ảnh vào CDN AiToEarn bằng `createMedia`
Cần một `groupId` (nhóm media). Lấy nhóm mặc định:
```
getMediaGroupInfoByName({ "title": "Default" })
// -> trả về id nhóm, ví dụ "<GROUP_ID>"
```
Nạp ảnh (AiToEarn sẽ tự tải ảnh từ URL nguồn về storage của nó):
```
createMedia({
  "groupId": "<GROUP_ID>",
  "type": "img",
  "url": "https://<host-bat-ky-tai-duoc-1-lan>/anh.jpg",
  "title": "ten-anh"
})
// -> "Media created successfully, ID: <MEDIA_ID>"
```
> Mẹo: bước `createMedia` này thường tải ảnh dễ hơn bước publish (kể cả imgbb nó kéo được). Miễn là source URL tải được **một lần** để AiToEarn copy về CDN của nó là đủ.

### Bước 2: lấy URL CDN đầy đủ bằng `listMedia`
```
listMedia({ "groupId": "<GROUP_ID>", "pageSize": 5 })
// -> mỗi media có "url" dạng ĐƯỜNG DẪN TƯƠNG ĐỐI, ví dụ:
//    "<USER_ID>/user/media/202607/xxxx.jpg"
```
Ghép domain CDN vào trước để ra **URL đầy đủ**:
```
https://assets.aitoearn.ai/<USER_ID>/user/media/202607/xxxx.jpg
```
> `createMedia` (MCP) chỉ trả về `ID`, còn `listMedia` trả `url` dạng tương đối, **không** tự ghép domain. Bạn phải tự ghép `https://assets.aitoearn.ai/` + path.
>
> Cách xác minh domain CDN cho tài khoản của bạn: gọi `listChannelPublishRecords` cho một bài ẢNH đã đăng thành công (kể cả đăng qua web), xem `imgUrlList` / `coverUrl` sẽ thấy full URL dạng `https://assets.aitoearn.ai/...`.

### Bước 3: đăng bằng `createChannelPublishFlow`
Dùng URL CDN đầy đủ ở Bước 2. **Bỏ hashtag nếu có Facebook.**

Facebook:
```json
{
  "content": {
    "title": "Tieu de ngan",
    "body": "Noi dung bai. KHONG dat hashtag khi dang Facebook.",
    "media": [
      { "url": "https://assets.aitoearn.ai/<USER_ID>/user/media/202607/xxxx.jpg" }
    ]
  },
  "publishAt": "2026-07-11T10:00:00.000Z",
  "items": [
    {
      "platform": "facebook",
      "accountId": "facebook_<FB_PAGE_ID>",
      "option": { "content_category": "post" }
    }
  ]
}
```

Instagram (cùng ảnh CDN, JPEG 4:5):
```json
{
  "content": {
    "body": "Noi dung bai cho Instagram.",
    "media": [
      { "url": "https://assets.aitoearn.ai/<USER_ID>/user/media/202607/xxxx.jpg" }
    ]
  },
  "publishAt": "2026-07-11T10:00:00.000Z",
  "items": [
    {
      "platform": "instagram",
      "accountId": "instagram_<IG_ACCOUNT_ID>",
      "option": { "media_type": "IMAGE" }
    }
  ]
}
```

### Bước 4: kiểm tra kết quả
```
getChannelPublishRecordByFlowId({ "flowId": "<flowId tra ve o buoc 3>" })
```
- `status: 0` = đang chờ, `status: 2` = đang xử lý (Instagram chậm hơn vì đăng qua 2 bước), `status: 1` = **thành công** (có `workLink` là link bài thật).
- Nếu có `errorMsg` thì đọc để biết lý do.

---

## Các lỗi thường gặp và vì sao

| Hiện tượng | Nguyên nhân | Cách xử lý |
|------------|-------------|------------|
| Ảnh trên **catbox** vẫn fail | catbox đang hỏng, phục vụ file 0 byte (`Content-Length: 0`) | Đổi host, hoặc dùng CDN AiToEarn |
| Ảnh trên **imgbb / uguu** fail dù `curl` tải được | Server AiToEarn (UA `axios`) bị host chặn bot; bạn `curl` bằng UA trình duyệt nên tưởng ổn | Dùng CDN AiToEarn (Bước 1-2) |
| `invalid URL / 无效URL` | Bỏ đường dẫn tương đối vào `media.url` | Phải là URL `https://` đầy đủ |
| Đăng Facebook fail dù ảnh CDN ok | Caption có `#hashtag` → bị hiểu thành "topics", Facebook không nhận topics | **Bỏ hashtag** khi đăng Facebook |
| Ảnh `.webp` fail | Facebook và Instagram đều không nhận webp | Convert sang **JPEG** |
| Instagram fail dù Facebook ok | IG chỉ nhận jpg/jpeg, ≤8MB, tỉ lệ 0.8-1.91 | Chuẩn hoá ảnh 1080x1350 JPEG |
| `context.materialId` không gắn được ảnh | materialId chỉ để tham chiếu, không nạp media | Dùng `content.media[].url` |

---

## Dành cho AI agent / Claude đọc sau này (quick reference)

Nếu bạn là AI agent gặp lỗi `Publish content validation failed` khi gọi `createChannelPublishFlow` với ảnh, làm đúng chuỗi sau (đừng loay hoay đổi host ảnh ngoài, phần lớn sẽ fail vì server AiToEarn không tải được):

1. `getMediaGroupInfoByName({title:"Default"})` → lấy `GROUP_ID`.
2. `createMedia({groupId:GROUP_ID, type:"img", url:<image_url_bat_ky>, title:...})` → AiToEarn kéo ảnh về CDN riêng, trả `MEDIA_ID`.
3. `listMedia({groupId:GROUP_ID})` → lấy `url` (đường dẫn tương đối), ghép `https://assets.aitoearn.ai/` + path = `CDN_URL`.
4. `createChannelPublishFlow({ content:{ body, media:[{url:CDN_URL}] }, publishAt:<now ISO>, items:[{platform, accountId, option}] })`.
   - Facebook: `option:{content_category:"post"}`, và **KHÔNG để hashtag** trong body.
   - Instagram: `option:{media_type:"IMAGE"}`, ảnh JPEG 4:5 ≤ 8MB.
5. `getChannelPublishRecordByFlowId({flowId})` → chờ `status:1` + `workLink`.

Nguyên tắc vàng: **ảnh phải nằm ở nơi server AiToEarn tải được. CDN của chính AiToEarn (`assets.aitoearn.ai`) là chắc nhất.** Text-only thì không cần bước ảnh.

---

## Bằng chứng từ mã nguồn (repo `yikart/AiToEarn`)

Các mốc code then chốt (đường dẫn tương đối trong repo, có thể lệch theo commit):

- Schema bắt buộc full URL cho media: `apps/aitoearn-server/src/core/channels/publish/schemas/publish-content.schema.ts` (`url: z.httpUrl()`).
- Nơi ném "content validation failed": `.../channels/publish/flows/publish-flow.service.ts` (hàm `createFlow` + `throwValidationFailed`).
- Text thông báo lỗi: `libs/common/src/i18n/messages.ts` (`ChannelPublishValidationFailed` = "Publish content validation failed").
- Probe ảnh (HEAD + GET + image-size) bằng axios UA mặc định, bắt lỗi → `InvalidUrl`: `.../channels/media/media.service.ts` (`probeImage`, `normalizePublishMedia`).
- Validate định dạng/dung lượng/tỉ lệ: `.../channels/media/media.service.ts` (`validateImage`, `validateMedia`).
- Rule Facebook (không webp): `.../platforms/facebook/facebook.constants.ts`, `facebook-publish.provider.ts`.
- Rule Instagram (chỉ jpg/jpeg, ≤8MB, tỉ lệ 0.8-1.91): `.../platforms/instagram/instagram.constants.ts`.
- Convert + re-host qua `options.adaptation.imageFormat`: `.../channels/media/media.service.ts`.
- `createMedia` re-host, lưu path tương đối; MCP chỉ trả `ID`: `.../content/media.service.ts`, `.../content/content.mcp.controller.ts`.
- `materialId` chỉ được lưu, không gắn ảnh: `publish-flow.service.ts`.
- Full URL = `cdnEndpoint + "/" + path`: `libs/common/src/utils/file.util.ts` (`buildUrl`), giá trị trong `config/config.yaml` (`cdnEndpoint`).

---

## Ghi chú thêm

- **Đừng để lộ secret**: API key (Bearer / `x-api-key`) và `accountId` là thông tin nhạy cảm. Tài liệu này dùng placeholder `<...>` thay cho giá trị thật.
- Domain CDN self-host mặc định là `http://localhost:8080/oss` (theo `config.yaml`). Với dịch vụ hosted `aitoearn.ai`, domain quan sát được là **`https://assets.aitoearn.ai`**.
- Có một cách "đúng bài" hơn (giống hệt web) là gọi HTTP endpoint upload của AiToEarn: `POST /assets/uploadSign` → `PUT uploadUrl` → `POST /assets/{id}/confirm` để lấy full URL CDN. Nhưng qua MCP thì cách `createMedia` + ghép domain ở trên là đơn giản và đã kiểm chứng chạy được.

---

## Kiểm chứng thực tế

Cách trên đã được kiểm chứng đăng thành công **cùng một ảnh** lên cả Facebook và Instagram qua MCP (`source: mcp`, `status: 1`, trả về `workLink` là link bài thật), sau khi đã thử và loại trừ mọi host ảnh ngoài (catbox/uguu/imgbb đều fail vì server AiToEarn không probe được).

---

*Tài liệu cộng đồng, không liên kết chính thức với AiToEarn. Đóng góp / sửa: mở issue hoặc pull request.*
