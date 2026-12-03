# Myanmar AI Recap — နောက်တစ်ဆင့် လုပ်ဆောင်ရန်

## ယခုအဆင့်တွင် ပြီးစီးထားသည်
- Login မလိုသော public app UI
- Android video picker
- Recap/voice/language/subtitle/blur settings
- Android multipart upload ကို FastAPI `POST /jobs` နှင့် ချိတ်ဆက်ထားခြင်း
- Upload အောင်မြင်မှုနှင့် backend job ID ပြသခြင်း
- HTTPS API URL ကို app ထဲတွင် ပြင်ဆင်နိုင်ခြင်း

## မပြီးသေးသော အဓိကအပိုင်းများ
1. HTTPS domain နှင့် cloud server တင်ခြင်း
2. Upload storage ကို private object storage သို့ ပြောင်းခြင်း
3. Job queue + worker (Redis/Celery/RQ စသည်) တည်ဆောက်ခြင်း
4. Speech-to-text, Burmese recap/translation, Burmese male/female TTS ချိတ်ဆက်ခြင်း
5. Subtitle timing/burn-in နှင့် FFmpeg video rendering
6. Blur detection/tracking ကို သီးခြား worker ဖြင့် တည်ဆောက်ခြင်း
7. Download endpoint, retention/deletion policy, privacy policy
8. Android APK/AAB build, device testing, Play Console release

## အရေးကြီး
အခု project က upload integration ပါဝင်တဲ့ starter ဖြစ်ပြီး အပြီးသတ် AI recap service မဟုတ်သေးပါ။
`DEFAULT_API_BASE_URL` ကို မိမိ HTTPS API domain နဲ့ အစားထိုးပြီးမှ server upload ကို စမ်းသပ်နိုင်သည်။
