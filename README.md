# مافيا بارتي | Mafia Party — Direct-Installable Multiplayer Mobile Game

تطبيق **مافيا بارتي** الجاهز للتثبيت المباشر على أندرويد (عبر **واتساب / تيليغرام**) وتشغيله على **آيفون (PWA عبر Safari)** — **يعمل أونلاين مباشرةً عبر الإنترنت (4G/5G/Wi-Fi) بدون الحاجة لإعداد Firebase أو بطاقة بنكية أو نشر على المتاجر**.

A complete real-time multiplayer **Mafia** party game built with **Flutter (Android, iOS & Web PWA)** featuring:
- **Built-in Zero-Setup Online Relay (`LiveRelayGameService`)**: End-to-end encrypted (`Ed25519` + `X25519` + `AES-256-GCM`) multiplayer over public WSS MQTT relays (`broker.emqx.io` / `broker.hivemq.com`) with automatic failover and deterministic broker parity routing.
- **Optional Firebase Backend (`/firebase/`)**: Keep your server-authoritative Cloud Functions + Firestore Security Rules backend ready for production scale whenever you run `flutterfire configure`.
- **Automated Moderator / Narrator**: State machine with timers, Arabic RTL & English UI, TTS voice narration, dark-noir synthesized sound cues, haptics, and screen wakelock.

---

## 1. Ready-to-Share Release Artifacts (`releases/`)

| File | Purpose |
| :--- | :--- |
| `releases/MafiaParty.apk` | Universal signed Android APK — works on every Android phone (arm64, armv7, x86_64). Best for sharing directly on **WhatsApp / Telegram**. |
| `releases/MafiaParty-arm64.apk` | Smaller signed Android APK for modern 64-bit Android phones (`arm64-v8a`). |
| `releases/MafiaParty-web-pwa.zip` | Cross-play Web/iOS PWA bundle — host on any static HTTPS host (GitHub Pages, Netlify, Cloudflare Pages) so **iPhone** users can play via Safari ("Add to Home Screen") in the same rooms as Android users! |

---

## 2. طريقة الإرسال والتثبيت على أندرويد (واتساب / تيليغرام)

1. أرسل ملف **`MafiaParty.apk`** (أو **`MafiaParty-arm64.apk`** للأجهزة الحديثة بحجم أصغر) لأصدقائك عبر **تيليغرام** أو **واتساب** (كملف / Document).
2. على هاتف أندرويد، اضغط على الملف لتثبيته.
3. إذا ظهرت رسالة *"تثبيت التطبيقات غير المعروفة"* (`Install unknown apps`)، اضغط **الإعدادات ← السماح من هذا المصدر** ثم **تثبيت**.
4. افتح التطبيق مباشرةً:
    - اكتب اسمك المستعار واختر رمزك.
    - اضغط **إنشاء غرفة خاصة** (أو **انضمام برمز الغرفة**).
    - حدد **رمز الغرفة بنفسك** (مثلاً `IRAQ77` من 3–16 حرفاً/رقماً إنكليزياً، أو اتركه فارغاً للتوليد التلقائي)، وحدد **عدد اللاعبين غير محدود (∞)**، واختر **الأدوار الداخلة في الكيم** (أو عدّل أعداد كل دور بدقة داخل اللوبي).
    - شارك رمز الغرفة مع أصدقائك أو اضغط **مشاركة الرابط** لإرسال الدعوة مباشرةً إلى واتساب/تيليغرام!

> **ملاحظة على iPhone (iOS):** آبل لا تسمح بتثبيت ملفات `.ipa` مباشرةً عبر واتساب/تيليغرام بدون توقيع مطور Apple Developer أو TestFlight. البديل الأسهل للآيفون هو رفع محتويات `releases/MafiaParty-web-pwa.zip` مجاناً على **GitHub Pages** أو **Netlify Drop**، ثم فتح الرابط في Safari والضغط على **مشاركة ← إضافة إلى الشاشة الرئيسية (Add to Home Screen)** — ويمكن للاعبي الآيفون والأندرويد اللعب معاً في نفس الغرفة وبنفس الرمز!

---

## 3. Project Folder Structure

```text
mafia_party/
├── README.md
├── releases/                                 # Built signed APKs + iOS/Web PWA zip
├── app/                                      # Flutter Android / iOS / Web PWA app
│   ├── pubspec.yaml
│   ├── assets/audio/                         # Synthesized noir WAV cues
│   ├── android/
│   │   ├── key.properties                    # Release signing config
│   │   └── app/
│   │       ├── upload-keystore.jks           # Dedicated RSA 2048-bit release keystore
│   │       ├── build.gradle.kts              # Release signing + conditional google-services
│   │       └── src/main/AndroidManifest.xml  # INTERNET, VIBRATE, mafiaparty:// deep link, TTS query
│   ├── ios/Runner/Info.plist                 # AR/EN localizations + mafiaparty:// URL scheme
│   ├── web/                                  # Dark-noir PWA manifest & iOS Safari tags
│   ├── lib/
│   │   ├── main.dart                         # Auto-selects Firebase or LiveRelay, Wakelock, deep links
│   │   ├── firebase_options.dart             # Optional FlutterFire config / emulator options
│   │   ├── engine/mafia_engine.dart          # Pure-Dart state machine (4 to ∞ unlimited players, runoffs, wins)
│   │   ├── core/theme/noir_theme.dart        # Midnight Noir dark theme
│   │   ├── l10n/app_strings.dart             # Full Arabic (RTL) & English strings
│   │   ├── models/game_models.dart           # Room, player, secret, mafia channel, event models
│   │   ├── providers/app_providers.dart      # Riverpod providers + live role balance preview
│   │   ├── services/
│   │   │   ├── game_backend_service.dart     # Shared abstract backend interface
│   │   │   ├── live_relay_game_service.dart  # Zero-setup E2E encrypted WSS MQTT multiplayer engine
│   │   │   ├── mqtt_ws_client.dart           # Pure-Dart OASIS MQTT v3.1.1 over WebSockets + failover
│   │   │   ├── relay_crypto.dart             # Ed25519 signing, X25519 ECDH, HKDF-SHA256, AES-256-GCM
│   │   │   ├── firebase_game_service.dart    # Optional Firebase backend adapter
│   │   │   ├── narrator_audio_service.dart   # AR/EN TTS, WAV cues, haptics
│   │   │   └── local_prefs_service.dart      # SharedPreferences persistence & active-room reconnect
│   │   ├── widgets/
│   │   │   ├── noir_widgets.dart             # AvatarSigil, PhaseBadge, CountdownBanner, RoleGuideSheet
│   │   │   └── secret_role_card.dart         # Press-and-hold / 8s auto-lock Privacy Shield card
│   │   └── screens/
│   │       ├── home_screen.dart              # Alias/avatar, Create Room (custom code, ∞ cap, 16-role setup)
│   │       ├── lobby_screen.dart             # Code, WhatsApp/Telegram share, QR, kick, 16-role toggles & counts
│   │       └── game_screen.dart              # Automated Moderator, all 16 role actions, Day Vote & End Reveal
│   └── test/
│       ├── widget_test.dart                  # Unit & widget tests (AR/EN, Privacy Shield, Screens)
│       └── relay_multiplayer_test.dart       # Full E2E encrypted relay simulation & 16-role engine tests
└── firebase/                                 # Optional server-authoritative Firebase backend
    ├── firebase.json
    ├── firestore.rules                       # Validated prototype rules; run with Emulator + JDK 25+ before deploy
    ├── firestore.indexes.json
    └── functions/                            # TypeScript Cloud Functions v2 + Vitest tests
```

---

## 4. الأوراق والقواعد الرسمية (16 دوراً)

- **قواعد التوازن (`strictDeckRules`)**: لكل ورقة ذات ميزة عند الصالحين تقابلها **ورقتان مواطن صالح**، وأوراق **فئة (ب)** تفتح بعد **11 لاعباً** (12+). ويمكن للمضيف إيقاف هذا القيد عبر **الوضع المرن**.
- **أوراق الصالحين**:
  - **فئة (أ)**: **شيخ الصالحين** (قبل الكشف مواطن عادي؛ عند كشف بطاقته نهاراً يحصل على حصانة من قتل وتسكيت المافيا وصوته بـ 3 أصوات)، **دكتور** (يحمي أي شخص كل ليلة بما فيهم نفسه أو مافيا)، **الولد الصالح** (عند إقصائه يختار لاعباً يخرج معه فوراً)، **الملاك الحارس** (من الجولة الثانية يثق بشخص ويشاركه مصيره عند الإقصاء)، **المواطن الصالح**.
  - **فئة (ب > 11)**: **محقق** (يفحص لاعباً كل ليلة، لا يكشف شيخ المافيا، وإن فحص الملاك الهابط أولاً صار ملاكاً)، **قناص الصالحين** (طلقة واحدة ليلاً؛ تصيب المافيا، وإذا أصابت صالحاً يخرج معه، وتضيع على الملاك الهابط)، **ملاك الحب** (يربط لاعبين بمصير واحد ويمكنه التأجيل لليلة الثانية فقط والتغيير مرة واحدة).
- **أوراق المافيا (تتصاعد حسب العدد)**: **شيخ المافيا** (5–8، يقود التصفية وطلقته تسبق القناص ولا يكشفه المحقق ويحصل على التسكيت في 5–8)، **مافيا التسكيت** (9–12، تسكيت بدون تكرار ليلتين)، **مافيا** (13–17، يرث صلاحيات التصفية والسباق عند خروج الشيخ)، **مافيا الساحر** (18–22 أو بديل مافيا 13–17، يعطل قدرات الصالحين ويحول الملاك الهابط إلى شيطان)، **مافيا قنبلة** (23–27، يأخذ يمينه ويساره عند خروجه باستثناء شيخ الصالحين المكشوف)، **مافيا جاسوس** (28–32، يستيقظ منفرداً ويتصل بالمافيا عند كشف مافيا أو ملاك هابط).
- **أوراق قيد المعرفة**: **الملاك الهابط** (محصن ليلاً حتى يكشفه الساحر شيطاناً أو المحقق ملاكاً فيختار أي ورقة ناقصة لفريقه)، **المهرج** (يفوز وحده إذا أُقصي بالتصويت النهاري، ويخسر إذا قُتل ليلاً).

---

## 5. Security & Anti-Cheat Architecture

### Built-in Live Relay Mode (Default — Zero Setup)
- **Cryptographic Identity**: Every device generates a persistent `Ed25519` signing keypair and `X25519` key-exchange pair (`uid = sha256(Ed25519Pub)[0..20]`). Host rejects any spoofed `senderUid` or invalid signature on `inbox`.
- **Session-Scoped Topics for Custom Codes**: Rooms publish an active session beacon at `mafiaparty/v1/r/<CODE>/beacon` pointing to `mafiaparty/v1/r/<CODE>/s/<SESSION_ID>/...`, preventing stale retained state when hosts reuse custom room codes.
- **Signed Public Snapshots**: `.../public` is signed by the host's `Ed25519` key and includes `phaseRemainingMs` so phone clock differences never desync countdown timers.
- **Per-Player Secret Isolation**: Secret roles, Detective/Spy inspection files, Cupid pairs, Guardian bonds, and Sniper bullets are encrypted individually with `X25519` ECDH + `HKDF-SHA256` + `AES-256-GCM` on `.../secret/<uid>` — even the public MQTT relay broker only sees ciphertext. Isolated Mafia Spy (`28–32`) stays isolated from Mafia allies & key until discovering Mafia or Fallen Angel.
- **Encrypted Mafia Channel**: Live Mafia night-vote sync uses a per-match 256-bit `mafiaChannelKey` sent **only** inside connected Mafia secret envelopes.
- **PIN Protection**: Room PINs are salted and stretched with iterated `SHA-256` and verified in constant time on the host.
- **Seamless Reconnection**: Hosted room state persists in `SharedPreferences`; guests reconnect seamlessly with their saved `uid` and receive their retained encrypted secret card.

*(Optional Firebase Cloud Functions mode uses server-authoritative Firestore Transactions, `scrypt` PIN hashes, and [firestore.rules](firebase/firestore.rules) — test rules locally against the Firebase Emulator Suite with JDK 25+ before deploying.)*

---

## 5. Development, Testing & Rebuilding

```bash
# Run Flutter static analysis & all unit/multiplayer/widget tests
cd mafia_party/app
flutter analyze
flutter test

# Rebuild signed Android Release APKs
flutter build apk --release
flutter build apk --release --split-per-abi

# Rebuild Web / iOS PWA bundle
flutter build web --release
```

### Optional: Switch to Firebase Cloud Backend
If you later decide to deploy on Google Play / App Store with a dedicated Firebase Blaze project:
```bash
cd mafia_party/firebase/functions && npm install && npm run build && npm test
cd .. && npx -y firebase-tools@latest deploy --only firestore,functions,auth
cd ../app && flutterfire configure --project=<YOUR_PROJECT_ID> --platforms=android,ios
```
When `firebase_options.dart` is configured via `flutterfire configure`, the app automatically uses `FirebaseGameService`.
