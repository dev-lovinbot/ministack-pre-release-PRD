---
Title: "PRD: Luồng Tạo Video Ads với AI Agent"
Status: "Bản nháp"
Version: "1.0"
Date: "2025-12-12"
Author: "Cong Nguyen"
Phase: "Giai đoạn 1"
Language: "vi"
---

# Tài liệu Yêu cầu Sản phẩm (PRD): Luồng AI Agent Tạo Video Ads

## 1. Giới thiệu
PRD này xác định các yêu cầu chức năng và kỹ thuật cho **AI Video Agent**, một tính năng cốt lõi của SaaS Marketing Kit Generator. Agent tự động hóa việc tạo video quảng cáo dạng ngắn chiều dọc (9:16) từ thông tin đầu vào sản phẩm và nhận diện thương hiệu.

### 1.1 Mục tiêu
*   Cho phép người dùng không chuyên tạo video quảng cáo chuyên nghiệp trong < 5 phút.
*   Đảm bảo tất cả video tuân thủ nghiêm ngặt "Business DNA" (Nhận diện Thương hiệu).
*   Tận dụng AI để nghiên cứu sâu và định hướng sáng tạo, không chỉ đơn thuần là sản xuất.

### 1.2 Phạm vi (Giai đoạn 1)
*   **Đầu vào:** Chat prompt, Business DNA, Hình ảnh từ Thư viện Sản phẩm.
*   **Đầu ra:** Video dọc 9:16 (MP4).
*   **Nền tảng:** Web Application (Giao diện Chat).
*   **Loại trừ:** Phụ đề tự động (Auto-captions), chỉnh sửa storyboard trực tiếp, xuất đa định dạng (Giai đoạn 2).

---

## 2. Luồng Người dùng (User Flow)

### 2.1 Quy trình Cấp cao
1.  **Kích hoạt:** Người dùng bắt đầu chat với yêu cầu quảng cáo cụ thể.
2.  **Làm rõ:** Agent hỏi 1-3 câu hỏi để xác định rõ ý định.
3.  **Nghiên cứu:** Agent tự động nghiên cứu xu hướng (trends) và câu dẫn (hooks).
4.  **Sáng tạo:** Agent tạo kịch bản -> storyboard -> video.
5.  **Xem lại:** Người dùng xem trước kết quả.

### 2.2 Sơ đồ Hoạt động
```mermaid
graph TD
    A[Yêu cầu Người dùng] --> B{Agent Làm rõ}
    B -->|Hỏi 1-3 câu| C[Phản hồi Người dùng]
    C --> D[Tự động Nghiên cứu]
    D --> E[Tạo Kịch bản]
    E --> F[Xem trước Storyboard]
    F --> G[Xử lý Tài nguyên]
    G --> H[Sản xuất Video]
    H --> I[Xuất Video 9:16]
```

---

## 3. Yêu cầu Chức năng

### 3.1 Khởi tạo & Ngữ cảnh
| ID | Yêu cầu | Mô tả | Tiêu chí Chấp nhận |
| :--- | :--- | :--- | :--- |
| **FR-01** | **Tải Ngữ cảnh** | Hệ thống phải tải Business DNA và Dữ liệu Sản phẩm trước khi bắt đầu chat. | Agent biết màu sắc thương hiệu, tông giọng và chi tiết sản phẩm mà không cần hỏi lại. |
| **FR-01b** | **Giao diện Input** | Khu vực nhập chat bao gồm các icon/tùy chọn nhanh để cấu hình: <br>1. **Loại Video** (Icon)<br>2. **Visual Ref** (Icon đính kèm)<br>3. **Audio Vibe** (Icon nhạc)<br>4. **Cài đặt khác** (Thời lượng, Đối tượng). | Các cấu hình hiển thị dưới dạng tags/pills trong khung nhập liệu (tương tự giao diện "Lovart"). |
| **FR-01c** | **Dự án Gần đây** | Hiển thị danh sách dự án gần đây bao gồm thẻ "Tạo Dự án Mới". | Nhấn "Mới" để xóa ngữ cảnh; Nhấn vào dự án để tải lại lịch sử. |
| **FR-01d** | **Thư viện Template** | Hiển thị các video mẫu được tổ chức theo danh mục (tabs/tags như "Promo", "AI Avatar"). Thẻ gồm: Thumbnail, Tên, Mô tả ngắn. | Người dùng có thể lọc template theo danh mục. |
| **FR-01e** | **Chi tiết Template (Modal)** | Thêm nút "Xem chi tiết/Clone" trên thẻ template. Khi bấm hiển thị Modal chứa: Video preview, Cấu hình chi tiết (Prompt mẫu, Style, Audio). | Modal có nút "Sử dụng Template này" (Clone). |
| **FR-01f** | **Sử dụng Template** | Khi chọn "Sử dụng", hệ thống tự động điền cấu hình từ template vào input prompt của người dùng. | Chuyển trạng thái sang Chat với Agent với context đã được thiết lập sẵn. |
| **FR-02** | **Làm rõ Ý định** | Agent phải hỏi 1-3 câu hỏi chiến lược dựa trên cấu hình ban đầu. | Câu hỏi tập trung làm rõ chi tiết chưa có trong cấu hình (ví dụ: chi tiết khuyến mãi cụ thể). |

### 3.2 Nghiên cứu Tự động (Smart Agent)
| ID | Yêu cầu | Mô tả | Tiêu chí Chấp nhận |
| :--- | :--- | :--- | :--- |
| **FR-03** | **Phân tích Trend & Hook** | Agent tìm kiếm trên internet các "Winning Hooks" (câu dẫn hiệu quả) và định dạng đang thịnh hành trong ngách. | Hệ thống xác định ít nhất 3 hooks/trends liên quan. |
| **FR-04** | **Quét Đối thủ** | Agent quét nội dung đối thủ để tham khảo. | Đầu ra bao gồm insight về phong cách đối thủ (internal log). |
| **FR-05** | **Tự động Tiếp tục** | Giai đoạn nghiên cứu hoàn thành mà không cần người dùng xác nhận. | Tự động chuyển sang bước Viết kịch bản sau khi thu thập dữ liệu. |

### 3.3 Chiến lược & Kịch bản
| ID | Yêu cầu | Mô tả | Tiêu chí Chấp nhận |
| :--- | :--- | :--- | :--- |
| **FR-06** | **Tạo Kịch bản Đơn** | Tạo 1 kịch bản tối ưu nhất dựa trên hook/góc độ tốt nhất đã xác định. | Kịch bản phải tuân theo framework (ví dụ: PAS, AIDA). |
| **FR-07** | **Logic Dễ đọc** | Kịch bản phải được tối ưu cho tốc độ đọc voiceover (120-150 từ/phút). | Độ dài kịch bản khớp với thời lượng video mục tiêu (15s/30s). |

### 3.4 Kế hoạch Hình ảnh (Storyboard)
| ID | Yêu cầu | Mô tả | Tiêu chí Chấp nhận |
| :--- | :--- | :--- | :--- |
| **FR-08** | **Tạo Storyboard** | Tạo phân cảnh chi tiết: Kịch bản, Thời lượng, Mô tả Hình ảnh, Animation. | Bao phủ toàn bộ dòng thời gian của video. |
| **FR-09** | **Chế độ Xem trước** | Hiển thị storyboard trực quan cho người dùng. | Người dùng có thể xem nhưng KHÔNG THỂ chỉnh sửa text/cảnh trong Giai đoạn 1. |

### 3.5 Xử lý Tài nguyên (Asset Pre-processing)
| ID | Yêu cầu | Mô tả | Tiêu chí Chấp nhận |
| :--- | :--- | :--- | :--- |
| **FR-10** | **Nâng cấp Ảnh (Upscale)** | Tự động nâng cao chất lượng ảnh sản phẩm độ phân giải thấp từ thư viện. | Độ phân giải ảnh cuối cùng tương đương >= 1080p. |
| **FR-11** | **Tách nền (Background Removal)** | Xóa nền khỏi ảnh sản phẩm để xếp lớp (layering). | Cắt sạch chủ thể sản phẩm chính. |

### 3.6 Động cơ Sản xuất (Production Engine)
| ID | Yêu cầu | Mô tả | Tiêu chí Chấp nhận |
| :--- | :--- | :--- | :--- |
| **FR-12** | **Motion Graphics** | Tạo video sử dụng animation dựa trên code (tương đương CSS/Canvas/After Effects) cho tài nguyên thương hiệu. | Chuyển cảnh mượt mà, đúng font/màu thương hiệu. |
| **FR-13** | **Gen AI Video** | Tạo các clip trừu tượng/b-roll qua AI cho các cảnh thiếu tài nguyên thật. | Phong cách nhất quán với mood thương hiệu. |
| **FR-14** | **Stock Voiceover** | Tạo âm thanh TTS (Text-to-Speech) sử dụng giọng stock đã chọn. | Không yêu cầu lip-sync (phong cách voiceover). |
| **FR-15** | **Đồng bộ Nhạc (Music Sync)** | Tự động chọn nhạc nền và đồng bộ các điểm cắt với nhịp (beat). | Áp dụng audio ducking (nhạc nhỏ lại khi có giọng đọc). |

### 3.7 Đầu ra (Output)
| ID | Yêu cầu | Mô tả | Tiêu chí Chấp nhận |
| :--- | :--- | :--- | :--- |
| **FR-16** | **Render 9:16** | Kết xuất video cuối cùng ở độ phân giải 1080x1920 (Dọc). | Định dạng MP4, dung lượng file < 50MB. |

---

## 4. Yêu cầu Phi chức năng
*   **Hiệu năng:** Tổng thời gian tạo (từ Kịch bản đến Video) < 3 phút.
*   **Độ tin cậy:** Độ chính xác tách nền > 90%.
*   **Khả năng mở rộng:** Hỗ trợ các yêu cầu tạo video đồng thời.

## 5. Yêu cầu UI/UX
*   **Giao diện Chat:** Chat gọn gàng, tối giản dành riêng cho Agent.
*   **Khu vực Xem trước:** Màn hình chia đôi (split screen) hoặc modal chuyên dụng để xem trước Storyboard/Video.
*   **Chỉ báo Tiến trình:** Các bước trực quan rõ ràng (Đang nghiên cứu -> Đang viết -> Đang render).
