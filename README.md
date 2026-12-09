name: Build Android APK

# Telefondan: repo -> Actions -> "Build Android APK" -> Run workflow
on:
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: Expo projesini oluştur ve bağımlılıkları kur
        run: |
          npx create-expo-app@latest ultron-app --template blank
          cd ultron-app
          npx expo install \
            react-native-executorch react-native-executorch-expo-resource-fetcher \
            react-native-sherpa-onnx \
            expo-audio expo-sqlite expo-dev-client \
            react-native-svg react-native-reanimated
          cp ../App.js ../ultron.js ../db.js ../UltronFace.js ../models.js ../app.json .

      - name: Android projesini üret (prebuild)
        working-directory: ultron-app
        run: npx expo prebuild --platform android --no-install

      - name: APK derle
        working-directory: ultron-app/android
        run: |
          echo "org.gradle.jvmargs=-Xmx4g -XX:MaxMetaspaceSize=1g" >> gradle.properties
          chmod +x gradlew
          ./gradlew assembleRelease -PreactNativeArchitectures=arm64-v8a

      - name: APK'yı yayınla (Releases)
        uses: softprops/action-gh-release@v2
        with:
          tag_name: build-${{ github.run_number }}
          name: Ultron APK build ${{ github.run_number }}
          files: ultron-app/android/app/build/outputs/apk/release/app-release.apk

      - name: APK'yı artifact olarak da yükle
        uses: actions/upload-artifact@v4
        with:
          name: ultron-apk
          path: ultron-app/android/app/build/outputs/apk/release/app-release.apk
