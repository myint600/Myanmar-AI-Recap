# Google Play Store release checklist — Myanmar AI Recap

- [ ] Finish Android registration and login screens and connect to `/auth/register`, `/auth/login`, `/auth/me`.
- [ ] Add secure token storage (Android Keystore-backed storage); never embed admin credentials or server secrets in the APK.
- [ ] Build a separate admin dashboard with pending/approved/blocked user lists and approve/block actions.
- [ ] Finish the AI pipeline, Burmese male/female TTS, subtitles, blur and MP4 rendering; current backend job worker is a placeholder.
- [ ] Deploy API with HTTPS, managed secrets, persistent database, backups, private video storage, deletion lifecycle, monitoring and abuse protection.
- [ ] Prepare privacy policy, terms, content-rights notice, support contact and accurate Data safety disclosures.
- [ ] Create Play Console developer account, app listing, icon, screenshots, feature graphic and store description.
- [ ] Complete internal testing, closed testing and any Play Console testing requirements applicable to the developer account.
- [ ] Build a signed Android App Bundle (AAB), protect signing keys, and submit for Play review.

Public users have free access after admin approval. There is no subscription or payment tier in this product plan. Hosting and AI inference still incur operating costs for the app owner.
