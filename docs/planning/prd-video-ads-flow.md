---
title: "PRD: AI Video Ads Agent Flow"
status: "Draft"
version: "1.0"
date: "2025-12-12"
author: "Cong Nguyen"
phase: "Phase 1"
---

# Product Requirements Document: AI Video Ads Agent Flow

## 1. Introduction
This PRD defines the functional and technical requirements for the **AI Video Agent**, a core feature of the SaaS Marketing Kit Generator. The Agent automates the creation of vertical short-form video ads (9:16) from product inputs and brand identity.

### 1.1 Goals
*   Enable non-technical users to create professional video ads in < 5 minutes.
*   Ensure all videos strictly adhere to "Business DNA" (Brand Identity).
*   Leverage AI for deep research and creative direction, not just production.

### 1.2 Scope (Phase 1)
*   **Input:** Chat prompt, Business DNA, Product Library images.
*   **Output:** 9:16 Vertical Video (MP4).
*   **Platform:** Web Application (Chat Interface).
*   **Excluded:** Auto-captions, direct storyboard editing, multi-format export (Phase 2).

---

## 2. User Flow

### 2.1 High-Level Process
1.  **Trigger:** User initiates chat with specific ad request.
2.  **Clarification:** Agent asks 1-3 questions to refine intent.
3.  **Research:** Agent autonomously researches trends/hooks.
4.  **Creation:** Agent generates scripts -> storyboard -> video.
5.  **Review:** User previews result.

### 2.2 Activity Diagram
```mermaid
graph TD
    A[User Request] --> B{Agent Clarification}
    B -->|Ask 1-3 Qs| C[User Response]
    C --> D[Auto Research]
    D --> E[Script Generation]
    E --> F[Storyboard Preview]
    F --> G[Asset Pre-processing]
    G --> H[Video Production]
    H --> I[Output 9:16 Video]
```

---

## 3. Functional Requirements

### 3.1 Initiation & Context
| ID | Requirement | Description | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-01** | **Context Loading** | System must load Business DNA and Product Data before chat starts. | Agent knows brand colors, tone, and product details without asking. |
| **FR-01b** | **Input Interface** | Chat input area includes quick-access icons/pills for configuration: <br>1. **Video Type** (Icon)<br>2. **Visual Ref** (Attachment Icon)<br>3. **Audio Vibe** (Music Icon)<br>4. **Settings** (Duration, Audience). | Configurations are visible as tags/pills within the input box (similar to "Lovart" interface). |
| **FR-01c** | **Recent Projects** | Display list of recent projects including a "Create New Project" card. | Clicking "New" clears context; Clicking a project loads history. |
| **FR-01d** | **Template Gallery** | Display video templates organized by categories (tabs/tags like "Promo", "AI Avatar"). Cards show: Thumbnail, Name, Short Desc. | User can filter templates by category. |
| **FR-01e** | **Template Details (Modal)** | Add "View Details/Clone" button on template card. Clicking opens a Modal showing: Video preview, Detailed config (Sample Prompt, Style, Audio). | Modal includes "Use this Template" button. |
| **FR-01f** | **Use Template** | When "Use" is selected, system auto-fills configuration from template into user's input prompt. | Transitions to Chat with Agent with context pre-set. |
| **FR-02** | **Intent Clarification** | Agent must ask 1-3 strategic questions based on initial config. | Questions refine specific details not covered in config (e.g., specific promotion details). |

### 3.2 Automated Research (Smart Agent)
| ID | Requirement | Description | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-03** | **Trend & Hook Analysis** | Agent searches internet for "Winning Hooks" and trending formats in the niche. | System identifies at least 3 relevant hooks/trends. |
| **FR-04** | **Competitor Scan** | Agent scans competitor content for reference. | Output includes insights on competitor styles (internal log). |
| **FR-05** | **Auto-Proceed** | Research phase completes without requiring user confirmation. | Transition to Scripting happens automatically after data gathering. |

### 3.3 Strategy & Scripting
| ID | Requirement | Description | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-06** | **Single Script Generation** | Generate 1 optimized script based on the best identified hook/angle. | Script must follow a proven framework (e.g., PAS, AIDA). |
| **FR-07** | **Readability Logic** | Scripts must be optimized for voiceover pacing (120-150 wpm). | Script length matches target video duration (15s/30s). |

### 3.4 Visual Planning (Storyboard)
| ID | Requirement | Description | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-08** | **Storyboard Generation** | Generate scene-by-scene breakdown: Script, Duration, Visual Desc, Animation. | Full coverage of the video timeline. |
| **FR-09** | **Preview Mode** | Display storyboard visually to user. | User can view but CANNOT edit text/scenes in Phase 1. |

### 3.5 Asset Pre-processing
| ID | Requirement | Description | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-10** | **Image Upscale** | Automatically enhance low-res product images from library. | Final image resolution >= 1080p equivalent. |
| **FR-11** | **Background Removal** | Remove backgrounds from product images for layering. | Clean cutout of main product subject. |

### 3.6 Production Engine
| ID | Requirement | Description | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-12** | **Motion Graphics** | Generate video using code-based animation (CSS/Canvas/After Effects equivalent) for brand assets. | Smooth transitions, correct brand fonts/colors. |
| **FR-13** | **Gen AI Video** | Generate abstract/b-roll clips via AI for scenes lacking assets. | Cohesive style with brand mood. |
| **FR-14** | **Stock Voiceover** | Generate TTS audio using selected stock voice. | Lip-sync not required (voiceover style). |
| **FR-15** | **Music Sync** | Auto-select background music and sync cuts to beat. | Audio ducking applied (music lowers when voice speaks). |

### 3.7 Output
| ID | Requirement | Description | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-16** | **9:16 Rendering** | Render final video in 1080x1920 (Vertical). | MP4 format, < 50MB file size. |

---

## 4. Non-Functional Requirements
*   **Performance:** Total generation time (from Script to Video) < 3 minutes.
*   **Reliability:** Background removal accuracy > 90%.
*   **Scalability:** Support concurrent generation requests.

## 5. UI/UX Requirements
*   **Chat Interface:** Clean, minimal chat specifically for the Agent.
*   **Preview Area:** Split screen or dedicated modal for Storyboard/Video preview.
*   **Progress Indicator:** Clear visual steps (Researching -> Writing -> Rendering).
