# Lightweight Baby for Android

Lightweight Baby is a free gym log and workout tracker: no ads, no account, no subscription, works offline, all data stays on the phone. The Android app has no internet permission at all.

- Site: https://lightweight.h0b0.dev/android/
- iPhone: https://apps.apple.com/app/id6841124714
- Google Play: https://play.google.com/store/apps/details?id=dev.h0b0.lightweight

This repo has no source code. It only hosts **releases**: the same Google-signed APK that Google Play delivers. Because the signature is the same, you can update from Google Play over this APK and keep your data.

**Download:** [latest release](https://github.com/yanislav-igonin/lightweight-baby-android/releases/latest)

## Signing certificate

SHA-256:

```
4b:c1:1e:be:ff:fa:b7:80:36:52:8c:9e:08:6b:51:17:4a:c2:5d:65:00:40:c9:f2:3e:3a:79:ce:2d:15:56:70
```

Verify the file before installing:

```
apksigner verify --print-certs LightweightBaby-<version>.apk
```

The `certificate SHA-256 digest` must equal `4bc11ebefffab78036528c9e086b51174ac25d650040c9f23e3a79ce2d155670`. Each release also lists the SHA-256 of the APK file itself.

## Obtainium (auto updates)

1. Install [Obtainium](https://github.com/ImranR98/Obtainium).
2. Add app, paste `https://github.com/yanislav-igonin/lightweight-baby-android`, tap Add. Or open `obtainium://add/https://github.com/yanislav-igonin/lightweight-baby-android` on the phone.
3. Obtainium installs the APK and checks this repo for new releases.

---

## По-русски

Lightweight Baby: бесплатный дневник тренировок для зала. Без рекламы, аккаунта и подписки, работает без интернета, все данные остаются на телефоне. У Android-версии вообще нет разрешения на интернет.

- Сайт: https://lightweight.h0b0.dev/ru/android/
- iPhone: https://apps.apple.com/app/id6841124714
- Google Play: https://play.google.com/store/apps/details?id=dev.h0b0.lightweight

Здесь нет исходного кода, только **релизы**: тот же APK с подписью Google, что раздает Google Play. Подпись совпадает, поэтому приложение можно обновить из Google Play поверх этого APK без потери данных.

**Скачать:** [последний релиз](https://github.com/yanislav-igonin/lightweight-baby-android/releases/latest)

Проверка: `apksigner verify --print-certs LightweightBaby-<версия>.apk`, значение `certificate SHA-256 digest` должно быть `4bc11ebefffab78036528c9e086b51174ac25d650040c9f23e3a79ce2d155670`.

Obtainium (автообновления): установите [Obtainium](https://github.com/ImranR98/Obtainium), нажмите Add app, вставьте `https://github.com/yanislav-igonin/lightweight-baby-android` и нажмите Add.
