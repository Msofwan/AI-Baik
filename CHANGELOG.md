# Changelog

All notable changes to AI Baik will be documented in this file.

## [2.0.1] - 2026-01-10

### 🔧 Improvements

- **Smoother AI Responses** - Refined prompts to produce more natural, flowing responses without markdown formatting
- **Video Context in Follow-up Chat** - AI can now re-examine the actual video when answering follow-up questions, instead of relying only on the initial description

---

## [2.0.0] - 2026-01-06

### 🎬 Major Release: Video Description

New Features:
- **Video Description Tab** - New dedicated tab for video content
- **Camera Recording** - Record videos up to 2 minutes for AI description
- **YouTube Support** - Paste YouTube URLs to get video descriptions
- **Share Intent** - Describe videos shared from other apps (Gallery, WhatsApp, etc.)
- **Video Preview** - Play/pause recorded videos before sending for description

Accessibility Improvements:
- Camera direction announced when entering video recording mode
- Auto-focus on stop button when recording starts
- Play/pause controls with TalkBack support

Technical Improvements:
- Gemini File API for video uploads (up to 100MB)
- Network connectivity checks before upload
- Retry mechanism with exponential backoff
- Improved prompts with no-markdown output for screen readers
- People description rules (skin tone, body shape, clothing) for both images and videos

---

## [1.1.0] - 2025-12-30

### ✨ New Features

- **Share Photo** - Share described photos directly to other apps (Instagram, WhatsApp, etc.)
  - Share button appears after image description is ready


---

## [1.0.0] - 2025-12-30

### 🎉 Initial Release

Core Features
- Camera capture with instant AI-powered image descriptions
- Follow-up chat to ask questions about described images
- Share intent support - describe images from other apps
- Session recovery - continue where you left off

Accessibility
- Full TalkBack screen reader support
- Optimized focus order for all screens
- Live region announcements for status updates
- Large touch targets (72dp minimum)
- Haptic feedback for actions

Languages
- English (default)
- Bahasa Indonesia

Settings
- API key configuration with validation
- Language selection (affects AI responses)
- Default camera preference (front/back/last used)
- Haptic feedback toggle

Technical
- Gemini 2.5 Flash model for fast responses
- Image compression to reduce API usage
- Rate limit protection with retry logic
- Timeout handling for slow connections

---

## Upcoming

Features planned for future releases:
- Additional language support
- Offline mode with cached responses
- Custom prompt templates
