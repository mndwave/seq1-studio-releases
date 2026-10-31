# SEQ1 Studio releases

Release metadata for **SEQ1 Studio** on Android. This repository holds no source code. It exists so app stores that
read metadata from a public repository can verify who publishes the app.

- `zapstore.yaml`: the [Zapstore](https://zapstore.dev) listing. Releases are signed by
  `npub18g370psjxd0f3ymd24rt2cj2fkjdl2hnxy42z8nzsghychzvep2qwrx49v`, and the APK signing certificate is linked to
  that key (NIP-C1).
- `fastlane/metadata/android/en-US/`: store texts and graphics.

Install routes, including the F-Droid repository and Obtainium: <https://media.seq1.net/apps/seq1-studio-native/index.html>.

The Zapstore and F-Droid builds contain no Google libraries (no Google Play services, no Firebase).
