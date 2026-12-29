# Phone login with a WhatsApp code: Flutter app and Node.js server

[![CI](https://github.com/arabybot/whatsapp-otp-login/actions/workflows/ci.yml/badge.svg)](https://github.com/arabybot/whatsapp-otp-login/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A complete login to copy into your own project. The person types a phone number, gets a six-digit code on WhatsApp, pastes it with one tap and is signed in. There is no Firebase and no SMS provider.

- [`server`](server): two files for Node.js and Express. They send the code, verify it, and keep users and sessions in the SQLite that ships with Node.js.
- [`app`](app): the Flutter login screen for Android and iOS, with a paste button, a countdown to a new code, and a session that stays after the app is closed.

| Number | Code | Wrong code |
| --- | --- | --- |
| ![Phone number field](docs/phone.png) | ![Code field with a paste button](docs/code.png) | ![A message says that the code is wrong](docs/wrong.png) |

## Try it without an account

The demo server answers as the real one does, prints each message in the terminal and sends nothing. Every code is `482913`.

```bash
cd server
npm install
npm run demo
```

```bash
cd app
flutter create --platforms=android,ios .
flutter run --dart-define=SERVER=http://10.0.2.2:3000
```

`10.0.2.2` is your computer as the Android emulator sees it. On the iOS simulator use `http://localhost:3000`.

## Send real codes

1. Create an account on [ArabyBot](https://arabybot.com) and open **OTP** in the dashboard. Choose the shared number, which needs no Meta account and no template, or your own WhatsApp number.
2. Copy the two keys into `server/.env` (see [`.env.example`](server/.env.example)).
3. Set `COUNTRY` in `server.js` to your country code, then run `npm start`.

Codes are prepaid, and a code that does not arrive is refunded. Prices by country: [WhatsApp OTP in 22 Arab countries](https://arabybot.com/guides/whatsapp-otp-arab-countries?lang=en).

## Details worth keeping when you change the code

- **The session belongs to the number in ArabyBot's answer**, never to a number that the app sends with the code. Otherwise anybody could ask for a code to their own phone and sign in as somebody else.
- **The two keys stay on the server.** Whatever is packed inside an app can be taken out of it.
- **Arabic digits are accepted.** Flutter's `FilteringTextInputFormatter.digitsOnly` refuses `٤٨٢٩١٣`, so the screen does not use it and the server converts the digits.
- **Android release builds need the internet permission** in `android/app/src/main/AndroidManifest.xml`. Flutter adds it to debug and profile builds only.
- **Behind Nginx or a load balancer**, turn on the `trust proxy` line in `server.js`, or the request limit sees all visitors as one.

The same two calls work from any language. Walkthroughs with the full code: [Node.js](https://arabybot.com/integrations/nodejs?lang=en), [Flutter](https://arabybot.com/integrations/flutter?lang=en), [Laravel](https://arabybot.com/integrations/laravel?lang=en), [Supabase](https://arabybot.com/integrations/supabase?lang=en), [Firebase](https://arabybot.com/integrations/firebase?lang=en), [Better Auth](https://arabybot.com/integrations/better-auth?lang=en).

## Tests

`npm test` in `server` starts the real server against the stand-in. The test of the screen needs the demo server: raise `limit: 5` in `server.js`, start `npm run demo`, then run `flutter test --dart-define=SERVER=http://127.0.0.1:3000 --update-goldens` in `app`. The CI does all of it on every change and once a month.

## بالعربية

تسجيل دخول كامل برقم الهاتف: يكتب المستخدم رقمه، فيصله رمز على واتساب، ويلصقه بلمسة ويدخل. في المستودع خادم Node.js من ملفين وشاشة Flutter لأندرويد وiOS، وتستطيع تجربتهما على جهازك بلا حساب وبلا إرسال أي رسالة. الشرح بالعربية: [رمز تحقق واتساب في Flutter](https://arabybot.com/integrations/flutter) و[في Node.js](https://arabybot.com/integrations/nodejs). من [عربي بوت](https://arabybot.com/solutions/whatsapp)، منصة بوت واتساب يرد على العملاء بالعربية.

## License

MIT. The Zain font in `app/test/fonts` draws the pictures above and is under the [SIL Open Font License](app/test/fonts/OFL.txt).
