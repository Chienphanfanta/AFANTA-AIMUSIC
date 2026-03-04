# AFANTA AI MUSIC – Master Plan

## 1) Tóm tắt sản phẩm
AFANTA AI MUSIC là nền tảng web giúp người dùng sáng tác, tối ưu, sản xuất và quảng bá âm nhạc bằng AI. Hệ thống phục vụ 4 nhóm chính:
- Nhạc sĩ/nhà sản xuất
- Ca sĩ/performer
- Creator nội dung số
- Người yêu âm nhạc có nhu cầu sáng tạo nhanh

Mục tiêu kinh doanh:
- Rút ngắn thời gian từ ý tưởng → bản demo → phát hành.
- Tạo hệ sinh thái công cụ “all-in-one” cho âm nhạc + video + marketing.
- Tối ưu retention bằng cộng đồng cộng tác và analytics.

---

## 2) Phân rã yêu cầu thành MVP và nâng cao

## 2.1 MVP (bắt buộc cho bản đầu)
### A. User Management
- Đăng ký/đăng nhập bằng Email + OAuth (Google, GitHub)
- Phân quyền: Admin / User / Premium
- Hồ sơ người dùng: avatar, bio, danh sách bài hát upload

### B. Workspace sáng tạo âm nhạc
- Story to Lyrics
- Lyrics Optimizer
- AI Music Composer (text-to-music)
- Cover Art Gen
- Xuất bản project (audio + metadata)

### C. Admin Control Panel
- Quản lý user, bài hát, lyric, cover
- Dashboard cơ bản: DAU, số bài tạo mới, dung lượng sử dụng
- Cờ nội dung vi phạm + khóa tài khoản

### D. Storage + thanh toán cơ bản
- Lưu audio/video/image lên cloud storage
- Gói Free/Premium (giới hạn số lần tạo hoặc thời lượng)

## 2.2 Giai đoạn 2 (mở rộng)
- Youtube to Suno Master
- Vision to Style
- Hit Song Analyzer
- MV Director + Music Video Auto Editor
- Social Media Kit
- Music Analytics nâng cao

## 2.3 Giai đoạn 3 (hệ sinh thái)
- Song Feedback & Collaboration Network
- AI Recommendation
- Multilingual Lyrics Translator
- Live Stream & Recording Studio
- AI playlist generator

---

## 3) Kiến trúc đề xuất

## 3.1 Frontend
- **Next.js (React + TypeScript)** để có SSR, routing chuẩn sản phẩm SaaS.
- **TailwindCSS + shadcn/ui** cho tốc độ phát triển UI nhanh.
- **State management**: Zustand hoặc Redux Toolkit (nếu workflow phức tạp).
- **Audio UX**: Web Audio API + wavesurfer.js để hiển thị waveform.

## 3.2 Backend
- **Node.js + NestJS** (hoặc Express + clean architecture nếu team nhỏ).
- Tách service theo domain:
  - Auth & User Service
  - Project Service
  - AI Orchestrator Service
  - Media Service
  - Billing Service
  - Admin Service

## 3.3 Data layer
- **PostgreSQL**: user, project, subscription, permission, audit logs.
- **Redis**: cache, queue status, rate limit.
- **Object Storage**: AWS S3 / GCS cho audio-video-image.
- **Queue**: BullMQ/RabbitMQ cho job AI dài (render, mastering, video).

## 3.4 AI Integration Layer
- Orchestrator quản lý:
  - Prompt template
  - API key rotation
  - Retry/backoff
  - Fallback model/provider
  - Cost tracking theo user/project

Providers khả dụng:
- OpenAI (lyrics, analysis, marketing content)
- SUNO hoặc provider text-to-music
- YouTube API (metadata/video signals)
- Dịch vụ fingerprint/copyright (ACRCloud/Shazam-like)

---

## 4) Thiết kế module chi tiết

## 4.1 Story to Lyrics
- Input: câu chuyện, mood, genre, ngôn ngữ, cấu trúc bài hát
- Output: lyrics (verse/chorus/bridge), rhyme scheme
- Nâng cao: nhiều phiên bản A/B để user chọn

## 4.2 Lyrics Optimizer
- Input: lyrics hiện có
- Chức năng:
  - Cải thiện vần/nhịp
  - Tối ưu độ dễ hát
  - Điều chỉnh theo persona nghệ sĩ
- Output: bản tối ưu + changelog “đã sửa gì”

## 4.3 AI Music Composer
- Input: prompt + BPM + key + genre + thời lượng
- Output: nhiều stem hoặc full mix
- Pipeline:
  1) sinh nhạc
  2) normalize loudness
  3) lưu metadata + waveform preview

## 4.4 Cover Art Gen
- Input: title, mood, style, màu chủ đạo
- Output: 1..N ảnh bìa chuẩn nền tảng (1:1, 4:5)
- Có cơ chế lọc nội dung vi phạm

## 4.5 MV Director / Video Auto Editor (phase 2)
- Đồng bộ beat/audio marker
- Auto-cut cảnh theo nhịp
- Overlay lyric/subtitle

## 4.6 Music Analytics
- Chỉ số:
  - completion rate
  - replay rate
  - segment drop-off
  - engagement theo kênh chia sẻ

---

## 5) Phân quyền và bảo mật
- JWT + Refresh token + rotation
- RBAC: admin/user/premium
- MFA cho admin
- Rate limiting theo IP + user
- Mã hóa dữ liệu nhạy cảm, quản lý secrets (Vault/Secrets Manager)
- Audit log cho mọi hành động quản trị

---

## 6) Thiết kế dữ liệu (core entities)
- `users(id, email, role, plan, created_at, status)`
- `profiles(user_id, display_name, avatar_url, bio)`
- `projects(id, user_id, title, genre, bpm, key, status)`
- `lyrics(id, project_id, content, version, language)`
- `tracks(id, project_id, storage_url, duration, loudness, format)`
- `covers(id, project_id, image_url, prompt, moderation_status)`
- `ai_jobs(id, user_id, project_id, module, provider, cost, status, logs)`
- `subscriptions(id, user_id, plan, renew_at, status)`
- `usage_events(id, user_id, event_type, value, created_at)`

---

## 7) API design gợi ý (REST)

### Auth
- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/oauth/callback`
- `POST /auth/refresh`

### Projects
- `POST /projects`
- `GET /projects/:id`
- `PATCH /projects/:id`
- `DELETE /projects/:id`

### AI Modules
- `POST /ai/story-to-lyrics`
- `POST /ai/lyrics-optimize`
- `POST /ai/compose`
- `POST /ai/cover-gen`
- `GET /ai/jobs/:id`

### Admin
- `GET /admin/users`
- `PATCH /admin/users/:id/role`
- `GET /admin/stats`
- `POST /admin/content/moderate`

---

## 8) Lộ trình triển khai thực tế (12 tuần)

## Sprint 1-2
- Setup monorepo, CI/CD, auth, user profile
- Thiết kế DB + migration

## Sprint 3-4
- Project workspace + upload media + basic player
- Story to Lyrics + Lyrics Optimizer

## Sprint 5-6
- AI Music Composer + Cover Art Gen
- Queue job + retry + logging

## Sprint 7-8
- Billing/plan limits + usage metering
- Admin dashboard bản đầu

## Sprint 9-10
- Hardening: security, moderation, copyright check
- Performance tuning + caching

## Sprint 11-12
- Beta release + observability + bugfix
- Chuẩn bị phase 2 modules

---

## 9) KPI đo hiệu quả
- Time-to-first-song < 10 phút
- Tỷ lệ user tạo ít nhất 1 project trong ngày đầu > 45%
- Retention D7 > 20% (MVP)
- Tỷ lệ chuyển đổi Free → Premium > 5%
- Chi phí AI trung bình / project nằm trong ngưỡng mục tiêu

---

## 10) Pháp lý và tuân thủ
- Điều khoản dịch vụ + chính sách quyền riêng tư rõ ràng
- Cơ chế xử lý khiếu nại bản quyền (takedown flow)
- Log nguồn dữ liệu và prompt để truy xuất khi tranh chấp
- Tuân thủ chính sách provider AI về nội dung cấm

---

## 11) Rủi ro chính và cách giảm thiểu
- **Chi phí AI tăng cao** → giới hạn usage theo plan, cache output, fallback model rẻ hơn.
- **Chất lượng output không ổn định** → đánh giá tự động + human feedback loop.
- **Vấn đề bản quyền** → fingerprint + cảnh báo trước khi publish.
- **Độ trễ xử lý audio/video** → queue + async UX + progressive rendering.

---

## 12) Đề xuất bước tiếp theo ngay
1. Chốt stack (Next.js + NestJS + PostgreSQL + S3 + Redis).
2. Đóng băng phạm vi MVP (4 module AI cốt lõi).
3. Thiết kế wireframe 5 màn hình chính:
   - Home
   - Workspace
   - Project detail
   - Profile
   - Admin dashboard
4. Viết OpenAPI spec cho toàn bộ endpoint MVP.
5. Triển khai Proof-of-Concept cho Story to Lyrics trong tuần đầu.
