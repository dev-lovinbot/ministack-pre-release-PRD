---
title: "PRD: Resource Collection Flow (Business DNA & Product Library)"
status: "Draft"
version: "1.0"
date: "2025-12-12"
author: "Cong Nguyen"
phase: "Phase 1"
---

# Product Requirements Document: Resource Collection Flow

## 1. Introduction
This PRD defines the requirements for the **Resource Collection** module, which serves as the foundational data layer for the Marketing Kit Generator. It consists of two main components: **Business DNA** (Brand Identity) and **Product Library**.

### 1.1 Goals
*   **Business DNA:** Establish a "Single Source of Truth" for brand consistency across all generated content.
*   **Product Library:** Create a ready-to-use repository of high-quality product assets.
*   **Automation:** Minimize manual data entry via website crawling and auto-processing.

### 1.2 Scope (Phase 1)
*   **Business DNA:** Single Brand per account. Website crawling + Manual fallback.
*   **Product Library:** Manual creation (Single item). Immediate image processing (Upscale + Remove BG).
*   **Platform:** Web Application.

---

## 2. User Flow

### 2.1 Business DNA Creation
1.  **Onboarding:** User enters website URL.
2.  **Auto-Crawl:** System scrapes logo, colors, fonts, and brand description.
3.  **Review/Edit:** User reviews scraped data. If crawl fails or is incomplete, User manually uploads Logo and picks Colors.
4.  **Save:** Profile saved as "Business DNA".

### 2.2 Product Library Addition
1.  **Add Product:** User clicks "Add New Product".
2.  **Input Details:** User enters Name, Description, Price, Link.
3.  **Upload Assets:** User uploads product images.
4.  **Auto-Process:** System immediately upscales and removes background of uploaded images.
5.  **Save:** Product added to library, ready for Video Agent.

---

## 3. Functional Requirements

### 3.1 Business DNA (Brand Identity)
| ID | Requirement | Description | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-B01** | **Website Crawler** | Auto-extract brand assets from provided URL. | Extracts: Logo (img), Colors (hex), Description (meta). |
| **FR-B02** | **Manual Fallback** | Allow manual input if crawl fails. | UI provides color picker, font selector, logo uploader. |
| **FR-B03** | **Brand Assets Storage** | Store valid assets in structured format. | Assets accessible by Video Agent context. |
| **FR-B04** | **Single Profile** | Limit account to 1 Brand Profile in Phase 1. | Attempting to create 2nd profile prompts upgrade/error. |

### 3.2 Product Library
| ID | Requirement | Description | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-P01** | **Manual Entry** | Form to input single product details. | Fields: Name, Description, Link, Price, Category. |
| **FR-P02** | **Image Upload** | Support multiple image uploads per product. | Max 10MB/file. Formats: JPG, PNG, WEBP. |
| **FR-P03** | **Auto-Upscale** | Automatically increase resolution of uploaded images. | Triggered immediately on upload. |
| **FR-P04** | **Auto-Remove BG** | Automatically remove background from main subject. | Triggered immediately on upload. Save as PNG (Transparent). |
| **FR-P05** | **Asset Versioning** | Keep both Original and Processed versions. | User can choose to revert to original if processing fails. |

---

## 4. Non-Functional Requirements
*   **Processing Speed:** Image processing (Upscale + BG Removal) < 10s per image.
*   **Crawler Success Rate:** > 70% for standard e-commerce sites.
*   **Storage:** Optimized storage for high-res assets (CDN).

## 5. UI/UX Requirements
*   **Brand DNA:** Visual preview of "Brand Kit" (Logo on colored background).
*   **Product Library:** Grid view of products with thumbnail preview.
*   **Upload State:** Visual progress bar for image processing steps.
