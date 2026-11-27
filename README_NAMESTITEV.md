# 40 Dni Meditacije – Android aplikacija (Kotlin + Jetpack Compose)

## 1. Izdelava `.apk` datoteke brez nameščanja programov (GitHub Actions v oblaku):
1. Odpakirajte `40DniMeditacijeAndroid.zip`.
2. Na [github.com](https://github.com) ustvarite nov repozitorij in vanj naložite celotno vsebino mape `40DniMeditacijeAndroid` (vključno s skrito mapo `.github/workflows/build-apk.yml`).
3. V repozitoriju odprite zavihek **Actions** → izberite **Build Android APK** → kliknite **Run workflow**.
4. Po približno 2–3 minutah se pod **Artifacts** pojavi prenos **`40DniMeditacije-APK`** z že prevedeno datoteko `app-debug.apk`.

## 2. Izdelava `.apk` ali `.aab` v Android Studiu na računalniku:
1. Odprite **Android Studio** -> **Open** -> izberite mapo `40DniMeditacijeAndroid`.
2. Počakajte, da Gradle prenese odvisnosti.
3. Izberite **Build -> Build Bundle(s) / APK(s) -> Build APK(s)** (ali **Generate Signed Bundle / APK** za objavo v Google Play).

## Vključene funkcionalnosti:
- **Dāna – prostovoljni dar prek PayPala (`paypal.me/mvalencic`):** Vgrajen gumb v zgornji vrstici, po zaključku meditacije in v zavihku *Napredek* z izbiro hitrih zneskov (3 €, 5 €, 10 €) ali poljubnega zneska.
- **Delovanje ob zaklenjenem zaslonu (`MeditationTimerService`):** Časovnik v ospredju z `PARTIAL_WAKE_LOCK` in `SystemClock.elapsedRealtime()`.
- **40-dnevni kurikulum v slovenščini (`MeditationData.kt`)** in **zvok tibetanske pojoče sklede (`SingingBowlPlayer.kt`)**.
