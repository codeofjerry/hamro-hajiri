# Hamro Hajiri — हाम्रो हाजिरी

सरल, छिटो र १००% अफलाइन-मैत्री नेपाली दैनिक हाजिरी तथा पेस्की (Advance) ट्र्याकिङ एप।  
यो एप **१ पुष २०८३** देखि **३० चैत्र २०९०** (कुल ८८ नेपाली महिना) सम्मको आधिकारिक विक्रम संवत् (BS) पात्रोमा आधारित छ।

## मुख्य विशेषताहरू

- **नेपाली मिति (BS):** `४ पुष २०८३, शनिवार` ढाँचामा आजको मिति अटोमेटिक हाइलाइट हुने।
- **सेफ्टी हाजिरी प्रणाली:** **✓** (काममा गएको) र **✕** (नगएको) मध्ये एक सक्रिय हुँदा अर्को निष्क्रिय (deactivated) हुन्छ; बदल्न वा हटाउन **हो / होइन** पपअपले पक्का गर्छ।
- **पेस्की हिसाब नेपालीमा:** English अंक (जस्तै `25000`) लेख्दा नेपालीमा स्वतः **`रु. २५,०००`** देखिन्छ र महिनाभरिको जम्मा पेस्की Home स्क्रिनमै देखिन्छ।
- **मासिक विवरण र PDF:** हरेक महिनाको पूरा विवरण तथा वार्षिक सारांश हेरेर **Save as PDF** निकाल्न सकिने।
- **प्रोफाइल र नाम रूपान्तरण:** प्रोफाइल फोटो अपलोड, English मा लेखेको नाम नेपालीमा स्वतः देखिने सुविधा, र **५ MB `localStorage` स्टोरेज स्टाटस बार** (भरिने अवस्था आए वार्निङ सहित)।
- **डिजाइन:** डार्क-मिक्स ब्लु ग्रेडिएन्ट, **`Google Sans`** टाइटल र **`Mukta`** फन्ट, तथा Light / Dark मोड टगल।
- **Google Sign-In र अटो क्लाउड सिंक:** **Firebase Spark Plan ($0/महिना)** मार्फत `hamro_hajiri_users` कलेक्सनमा अटोमेटिक ब्याकअप र सिंक।
- **अफलाइन PWA:** इन्टरनेट नहुँदा पनि चल्ने र फोनको Home Screen मा सिधै इन्स्टल गर्न मिल्ने।

## फाइल संरचना

```text
hamro-hajiri/
├── index.html      # मुख्य एप (hamro_hajiri.html लाई index.html नाम दिएर राख्नुहोस्)
├── manifest.json   # PWA सेटिङ र एप जानकारी
├── sw.js           # अफलाइन Service Worker (v2)
├── icon.svg        # ग्रेडिएन्ट ब्लु "हा" एप आइकन
└── README.md       # यो परिचय फाइल
```

## GitHub Pages मा चलाउने तरिका ($0/महिना)

1. यी सबै फाइलहरू आफ्नो `hamro-hajiri` (Public) GitHub repository मा अपलोड गरी **Commit changes** गर्नुहोस्।
2. **Settings → Pages → Build and deployment** मा गएर **Deploy from a branch** → **`main`** / **`(root)`** छानेर **Save** थिच्नुहोस्।
3. १–२ मिनेटमा तपाईंको लाइभ लिङ्क तयार हुन्छ:
   `https://<your-username>.github.io/hamro-hajiri/`

## फोनमा एप जस्तै राख्ने (Install as App)

- **Android (Chrome):** लिङ्क खोलेर **⋮ → Install app / Add to Home screen** थिच्नुहोस्।
- **iPhone (Safari):** लिङ्क खोलेर **Share → Add to Home Screen** थिच्नुहोस्।

## Firebase Firestore Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    match /hamro_hajiri_users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```
