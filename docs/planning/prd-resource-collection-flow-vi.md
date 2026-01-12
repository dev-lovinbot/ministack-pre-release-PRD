---
title: "PRD: Luồng Thu thập Tài nguyên (Business DNA & Thư viện Sản phẩm)"
status: "Bản nháp"
version: "1.0"
date: "2025-12-12"
author: "Cong Nguyen"
phase: "Giai đoạn 1"
language: "vi"
---

# Tài liệu Yêu cầu Sản phẩm (PRD): Luồng Thu thập Tài nguyên

## 1. Giới thiệu
PRD này xác định các yêu cầu cho module **Thu thập Tài nguyên**, đóng vai trò là lớp dữ liệu nền tảng cho Marketing Kit Generator. Nó bao gồm hai thành phần chính: **Business DNA** (Nhận diện Thương hiệu) và **Thư viện Sản phẩm**.

### 1.1 Mục tiêu
*   **Business DNA:** Thiết lập "Nguồn sự thật duy nhất" (Single Source of Truth) để đảm bảo tính nhất quán thương hiệu cho mọi nội dung được tạo ra.
*   **Thư viện Sản phẩm:** Tạo kho tài nguyên sản phẩm chất lượng cao sẵn sàng sử dụng.
*   **Tự động hóa:** Giảm thiểu việc nhập liệu thủ công thông qua crawl website và xử lý tự động.

### 1.2 Phạm vi (Giai đoạn 1)
*   **Business DNA:** Một Thương hiệu duy nhất trên mỗi tài khoản. Crawl website + Nhập thủ công khi lỗi.
*   **Thư viện Sản phẩm:** Tạo thủ công (Từng sản phẩm). Xử lý ảnh ngay lập tức (Upscale + Tách nền).
*   **Nền tảng:** Web Application.

---

## 2. Luồng Người dùng (User Flow)

### 2.1 Tạo Business DNA
1.  **Onboarding:** Người dùng nhập URL website.
2.  **Auto-Crawl:** Hệ thống quét logo, màu sắc, font chữ và mô tả thương hiệu.
3.  **Xem lại/Chỉnh sửa:** Người dùng xem lại dữ liệu đã quét. Nếu crawl lỗi hoặc thiếu, User tải lên Logo và chọn Màu thủ công.
4.  **Lưu:** Hồ sơ được lưu dưới dạng "Business DNA".

### 2.2 Thêm vào Thư viện Sản phẩm
1.  **Thêm Sản phẩm:** Người dùng nhấn "Thêm Sản phẩm Mới".
2.  **Nhập Chi tiết:** Người dùng nhập Tên, Mô tả, Giá, Link.
3.  **Tải lên Tài nguyên:** Người dùng tải lên hình ảnh sản phẩm.
4.  **Tự động Xử lý:** Hệ thống ngay lập tức nâng cấp chất lượng (upscale) và tách nền ảnh đã tải lên.
5.  **Lưu:** Sản phẩm được thêm vào thư viện, sẵn sàng cho Video Agent sử dụng.

---

## 3. Yêu cầu Chức năng

### 3.1 Business DNA (Nhận diện Thương hiệu)
| ID | Yêu cầu | Mô tả | Tiêu chí Chấp nhận |
| :--- | :--- | :--- | :--- |
| **FR-B01** | **Website Crawler** | Tự động trích xuất tài nguyên thương hiệu từ URL được cung cấp. | Trích xuất được: Logo (img), Màu sắc (hex), Mô tả (meta). |
| **FR-B02** | **Nhập liệu Thủ công** | Cho phép nhập thủ công nếu crawl thất bại. | Giao diện cung cấp bộ chọn màu, chọn font, upload logo. |
| **FR-B03** | **Lưu trữ Tài nguyên** | Lưu trữ tài nguyên hợp lệ theo định dạng có cấu trúc. | Tài nguyên có thể truy cập được bởi ngữ cảnh của Video Agent. |
| **FR-B04** | **Hồ sơ Đơn** | Giới hạn mỗi tài khoản chỉ 1 Hồ sơ Thương hiệu trong Giai đoạn 1. | Cố gắng tạo hồ sơ thứ 2 sẽ báo lỗi hoặc yêu cầu nâng cấp. |

### 3.2 Thư viện Sản phẩm
| ID | Yêu cầu | Mô tả | Tiêu chí Chấp nhận |
| :--- | :--- | :--- | :--- |
| **FR-P01** | **Nhập liệu Thủ công** | Biểu mẫu để nhập chi tiết từng sản phẩm đơn lẻ. | Các trường: Tên, Mô tả, Link, Giá, Danh mục. |
| **FR-P02** | **Tải lên Ảnh** | Hỗ trợ tải lên nhiều ảnh cho mỗi sản phẩm. | Tối đa 10MB/file. Định dạng: JPG, PNG, WEBP. |
| **FR-P03** | **Tự động Upscale** | Tự động tăng độ phân giải của ảnh tải lên. | Kích hoạt ngay lập tức khi upload. |
| **FR-P04** | **Tự động Tách nền** | Tự động xóa nền khỏi chủ thể chính. | Kích hoạt ngay lập tức khi upload. Lưu dưới dạng PNG (Trong suốt). |
| **FR-P05** | **Phiên bản Tài nguyên** | Giữ cả phiên bản Gốc và Đã xử lý. | Người dùng có thể chọn quay lại ảnh gốc nếu xử lý bị lỗi. |

---

## 4. Yêu cầu Phi chức năng
*   **Tốc độ Xử lý:** Xử lý ảnh (Upscale + Tách nền) < 10s mỗi ảnh.
*   **Tỷ lệ Crawl Thành công:** > 70% đối với các trang web thương mại điện tử tiêu chuẩn.
*   **Lưu trữ:** Lưu trữ tối ưu cho tài nguyên độ phân giải cao (CDN).

## 5. Yêu cầu UI/UX
*   **Brand DNA:** Xem trước trực quan "Brand Kit" (Logo trên nền màu thương hiệu).
*   **Thư viện Sản phẩm:** Chế độ xem lưới (grid) các sản phẩm với hình thu nhỏ (thumbnail).
*   **Trạng thái Upload:** Thanh tiến trình trực quan cho các bước xử lý ảnh.
