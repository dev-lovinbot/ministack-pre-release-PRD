---
stepsCompleted: [1, 2, 3, 4, 5]
inputDocuments: []
workflowType: 'product-brief'
lastStep: 1
project_name: 'ministack-pre-release'
user_name: 'Cong Nguyen'
date: '2025-12-12'
---
# Product Brief: ministack-pre-release

**Date:** 2025-12-12
**Author:** Cong Nguyen

---

<!-- Content will be appended sequentially through collaborative workflow steps -->

## Success Metrics

### North Star Metric
*   **Weekly Exported Videos:** Số lượng video hoàn chỉnh được user export thành công hàng tuần. (Thể hiện giá trị thực tế user nhận được).

### User Success Metrics
*   **Time-to-Value:** Thời gian từ lúc bắt đầu chat đến khi có video đầu tiên < 5 phút.
*   **Retention:** Tỷ lệ user quay lại tạo video thứ 2 trong vòng 7 ngày > 30%.
*   **Satisfaction:** Tỷ lệ user chấp nhận video (không yêu cầu regenerate quá 2 lần) > 80%.

### Business Objectives (Phase 1)
*   Validate nhu cầu thị trường thông qua việc user sử dụng hết hạn mức video miễn phí.
*   Thu thập dữ liệu feedback để cải thiện chất lượng AI Video Generation.

## MVP Scope (Phase 1)

### Core Features
1.  **Resource Collection:**
    *   **Business DNA:** Crawl website cơ bản + Nhập tay (Logo, Màu, Font). Giới hạn 1 Brand/User.
    *   **Product Library:** Thêm thủ công từng sản phẩm. Tự động Upscale & Tách nền ngay khi upload.

2.  **AI Video Agent:**
    *   **Input:** Chat prompt + Cấu hình ban đầu (Loại video, Visual Ref, Audio Vibe, Thời lượng).
    *   **Dashboard:** Hiển thị Dự án gần đây & Thư viện Template.
    *   **Process:** Auto-research -> Single Script (1 kịch bản) -> Storyboard Preview -> Video Generation.
    *   **Production:** Motion Graphics + Gen AI Video + Stock Voice + Music Sync.
    *   **Output:** Video dọc 9:16 (MP4).

### Out of Scope for MVP
*   **Hỗ trợ đa thương hiệu (Multi-brand Agency).**
*   **Nhập liệu hàng loạt (Bulk Import CSV/Shopify).**
*   **Chỉnh sửa Storyboard trực tiếp (Drag & drop edit).**
*   **Auto-captions (Phụ đề tự động).**
*   **Xuất đa định dạng (16:9, 1:1).**

### Future Vision
*   Mở rộng sang các format khác (Post ảnh, Carousel, Landing Page).
*   Tích hợp trực tiếp với TikTok/Meta Ads Manager để auto-booking.
*   AI Agent tự động tối ưu ads dựa trên data performance thực tế.

## Target Users

### Primary Users

**1. Solopreneur / SMB Owner (Chủ doanh nghiệp nhỏ)**
*   **Context:** Tự kinh doanh online, ngân sách marketing hạn hẹp (< 10 triệu/tháng), không có team design/video riêng.
*   **Pain Point:** Muốn chạy ads TikTok/Reels nhưng không biết quay dựng, thuê ngoài thì đắt (500k-1tr/video) và lâu.
*   **Goal:** Tự tạo được video quảng cáo trông "chuyên nghiệp" để chạy ads ra đơn ngay lập tức.
*   **Motivation:** Tiết kiệm chi phí, chủ động thời gian.

**2. Performance Marketer (In-house)**
*   **Context:** Làm việc tại các công ty bán lẻ/TMĐT, chịu áp lực phải test nhiều creative (mẫu quảng cáo) mới mỗi ngày.
*   **Pain Point:** Cạn ý tưởng (creative fatigue), designer không làm kịp tốc độ test ads.
*   **Goal:** Tạo nhanh hàng chục biến thể video khác nhau từ một sản phẩm để A/B test.
*   **Motivation:** Tăng ROAS (Lợi nhuận trên chi phí quảng cáo), giảm thời gian sản xuất thủ công.

### Secondary Users

**Agency / Freelancer**
*   **Context:** Nhận job quản lý fanpage hoặc chạy ads thuê.
*   **Goal:** Dùng tool để sản xuất phần "thô" nhanh hơn, sau đó tinh chỉnh lại bán cho khách hàng.

### User Journey (Video Creation Flow)
1.  **Discovery:** Thấy quảng cáo về tool "Tạo video ads từ link website".
2.  **Onboarding:** Nhập link web -> Hệ thống auto-generate Business DNA -> Wow moment.
3.  **Core Usage:** Chat với Agent "Làm video tết cho son môi X" -> Xem Storyboard -> Nhận Video 9:16.
4.  **Success:** Dùng video chạy ads ra đơn -> Quay lại dùng tiếp cho sản phẩm khác.

## Executive Summary

**SaaS Marketing Kit Generator** là nền tảng tự động hóa sáng tạo nội dung marketing, giúp biến thông tin sản phẩm và thương hiệu thành bộ tài nguyên quảng cáo hoàn chỉnh chỉ trong vài phút. Điểm đột phá nằm ở **AI Video Agent** - một trợ lý ảo đóng vai trò Giám đốc sáng tạo, tự động thực hiện từ khâu nghiên cứu, viết kịch bản đến sản xuất video quảng cáo (9:16) chất lượng cao, giúp user tiết kiệm thời gian và chi phí sản xuất.

---

## Core Vision

### Problem Statement
Các chủ doanh nghiệp và marketer gặp khó khăn trong việc sản xuất video quảng cáo và bộ nhận diện marketing một cách đều đặn, chất lượng cao do thiếu kỹ năng thiết kế chuyên sâu, thiếu thời gian cập nhật xu hướng hoặc ngân sách hạn hẹp để thuê agency.

### Problem Impact
*   **Chi phí cao:** Thuê agency hoặc freelancer tốn kém.
*   **Thời gian dài:** Quy trình sản xuất video truyền thống mất từ vài ngày đến vài tuần.
*   **Thiếu nhất quán:** Khó duy trì nhận diện thương hiệu đồng nhất qua nhiều chiến dịch.
*   **Bỏ lỡ xu hướng:** Không kịp bắt trend để tối ưu hiệu quả quảng cáo.

### Why Existing Solutions Fall Short
*   **Công cụ edit (CapCut, Canva):** Vẫn cần người dùng tự tư duy kịch bản và thao tác thủ công nhiều.
*   **Công cụ AI rời rạc:** User phải dùng nhiều tool (ChatGPT viết kịch bản, Midjourney tạo ảnh, Runway tạo video) rồi ghép lại, quy trình không liền mạch.
*   **Thiếu Business Context:** Các công cụ hiện tại thường tạo video chung chung, không bám sát "Business DNA" (font, màu, tone-of-voice) của thương hiệu.

### Proposed Solution
Nền tảng SaaS "All-in-one" sử dụng AI để tự động hóa quy trình sản xuất Marketing Kit từ Business DNA và Thư viện sản phẩm.

#### Key Flow: AI Agent Video Ads Creation (Phase 1)

Quy trình tạo video quảng cáo thông qua giao diện chat với AI Agent:

1.  **Initiation (Khởi tạo):**
    *   User nhập mô tả yêu cầu ngắn.
    *   AI Agent hỏi 1-3 câu hỏi xác định hướng đi (Style, Viral Hook dạng câu hỏi/tình huống...).

2.  **Automated Research (Nghiên cứu tự động):**
    *   Agent tự động quét thông tin từ Internet: Trend hiện tại, Video đối thủ, và các "Winning Hooks" (câu dẫn khách hiệu quả).
    *   Tự động chuyển sang bước tiếp theo (không cần user xác nhận kết quả research).

3.  **Strategy & Scripting (Chiến lược & Kịch bản):**
    *   Tạo 1 kịch bản tối ưu nhất (Single Optimized Script) dựa trên hook đã chọn.
    *   Kiểm tra độ dễ đọc (Readability check) đảm bảo tốc độ voiceover tự nhiên (120-150 từ/phút).

4.  **Visual Planning (Storyboard):**
    *   Tạo Storyboard chi tiết từng cảnh: Script, Thời lượng (Duration), Mô tả hình ảnh (Visual Description), Animation.
    *   User xem Preview storyboard (Chế độ View-only, chưa hỗ trợ chỉnh sửa trực tiếp ở Phase 1).

5.  **Asset Pre-processing (Xử lý tài nguyên):**
    *   Tự động Upscale (nâng cấp chất lượng) hình ảnh sản phẩm.
    *   Tự động Remove Background (tách nền) để sẵn sàng cho thiết kế.

6.  **Production (Sản xuất):**
    *   **Visual:** Kết hợp Motion Graphics (từ brand assets) và Generative AI Video (cho các cảnh minh họa).
    *   **Audio:** Sử dụng Stock AI Voices (giọng đọc có sẵn) + Nhạc nền tự động khớp nhịp (Music Sync).
    *   *Lưu ý:* Chưa hỗ trợ Auto-captions ở Phase 1.

7.  **Output (Thành phẩm):**
    *   Xuất video định dạng dọc **9:16** (Tối ưu cho TikTok/Reels/Shorts).

### Key Differentiators
*   **Deep Research:** AI không chỉ "ghép ảnh thành video" mà thực sự nghiên cứu insight và trend trước khi làm.
*   **Business DNA Core:** Mọi sản phẩm đầu ra đều tự động tuân thủ nhận diện thương hiệu (Màu, Font, Tone-of-voice).
*   **Conversational Interface:** Đơn giản hóa quy trình dựng video phức tạp thành cuộc trò chuyện tự nhiên.
