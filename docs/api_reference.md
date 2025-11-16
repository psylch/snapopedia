# Snapopedia API 速查文档

> 面向前端与集成方，概述当前 FastAPI 服务可用的 HTTP 接口。

---

## 通用信息

- **Base URL**：`https://{host}/api/v1`
- **认证**：暂无，需要时由网关或后续版本补充
- **Content-Type**：除上传接口外均使用 `application/json`
- **错误格式**：
  ```json
  {
    "success": false,
    "error": "error_code",
    "message": "可读的错误提示"
  }
  ```

---

## 1. 系统健康检查

- **Endpoint**：`GET /health`
- **说明**：供监控或部署探针使用。
- **响应**：
  ```json
  {
    "success": true,
    "message": "OK",
    "data": {"status": "healthy"}
  }
  ```

---

## 2. 图片上传

- **Endpoint**：`POST /api/v1/images/upload`
- **用途**：将前端上传的原始图片保存到 Cloudflare R2，返回可公开访问的 URL。
- **请求**：`multipart/form-data`
  - `file`：必填，图片文件（jpg/png/webp）
- **成功响应**：
  ```json
  {
    "success": true,
    "url": "https://pub-xxx.r2.dev/original_image/1700000000_abcd1234.jpg"
  }
  ```
- **注意**：上传成功后需将返回的 `url` 传入后续生成接口。

---

## 3. 学习卡片生成

- **Endpoint**：`POST /api/v1/cards/generate`
- **用途**：触发 Pipeline（图像分析 → 卡片生成 → 图片高亮 → 语音）。
- **请求参数**：
  ```json
  {
    "image_url": "<必填，R2 图片 URL>",
    "user_preference": "可选，学习偏好标签",
    "central_object": "可选，若已有识别结果可直接传入"
  }
  ```
- **成功响应**：
  ```json
  {
    "success": true,
    "title": "细胞分裂",
    "desc": "描述 2-4 句",
    "central_object": "显微镜下细胞",
    "highlighted_image_url": "https://.../highlighted/xxx.png",
    "audio_url": "https://.../audio/xxx.mp3"
  }
  ```
- **降级策略**：高亮或音频生成失败时对应字段为 `null`，其余数据仍可用。

---

## 4. 多轮问答

- **Endpoint**：`POST /api/v1/chat`
- **用途**：基于已生成的卡片内容继续提问，支持可选语音回答。
- **请求参数**：
  ```json
  {
    "card_context": "{title}\n{desc}",
    "question": "用户提问",
    "conversation_id": "可选，服务端返回的 ID",
    "user_preference": "可选，与生成阶段一致",
    "image_url": "可选，原始图 URL",
    "need_audio": true
  }
  ```
- **成功响应**：
  ```json
  {
    "success": true,
    "answer": "2-4 句口语化回答",
    "conversation_id": "延续会话所需 ID",
    "audio_url": "可选，语音文件 URL"
  }
  ```
- **说明**：若 `need_audio=false`，`audio_url` 为空但文本仍返回。

---

## 5. 状态与错误码（节选）

| 错误码 | 场景 | 说明 |
|--------|------|------|
| `invalid_image_format` | 上传接口 | 不支持的文件类型 |
| `pipeline_image_unclear` | 卡片生成 | 图像分析判定不清晰 |
| `external_service_timeout` | 任意外部调用 | 触发超时配置 |
| `chat_context_missing` | 多轮问答 | `card_context` 为空 |

更多错误码详见 `src/utils/errors.py`。

---

## 6. 测试建议

1. 本地环境通过 `uv run uvicorn src.main:app --reload` 启动。
2. 使用 `HTTPie` 或 `curl` 分别验证三个主要接口。
3. 若集成前端，可依据本文件中请求/响应示例完成类型推断。

> 本文档会随着接口变更同步更新，提交前请确保示例中的字段与 Pydantic 模型一致（参考 `src/models/`）。
