# Myanmar AI Recap — Public Free Hybrid Android Starter

Android Studio project (Kotlin + Jetpack Compose) with a FastAPI backend scaffold.

## Public access decision
- Anyone can open and use the app; no Gmail, email, password, account, or admin approval.
- No subscription/payment in this version.
- Demo backend limits uploads to 5 per IP per hour by default to reduce abuse.

## Android prototype features
- Video picker
- Offline / Online AI / Hybrid mode selector
- Recap duration, male/female voice, language options
- Subtitle and blur toggles
- Public-use notice; no login UI

## Backend endpoints
- `GET /health`
- `POST /jobs` — public upload, no authentication
- `GET /jobs/{job_id}` — status by job UUID

## Important implementation status
This remains a starter project, not a finished production AI editor. Actual transcription, Burmese recap and translation, Burmese male/female TTS, subtitle timing/burn-in, blur tracking, and MP4 rendering require integration. Job state and rate limiting are currently in-memory demo implementations.

## Build
Open the project folder in Android Studio, install Android SDK 35, sync Gradle, and run on Android 8.0+.

## Production checklist
Before Play Store release, add HTTPS, persistent job storage, Redis/shared rate limits, queue/workers, secure object storage, automatic deletion, privacy policy, terms, crash monitoring, budget/abuse limits, and required Play Console disclosures. Keep provider keys server-side. Process only videos the uploader owns or is authorized to use.
