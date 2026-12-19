# JARVIS
name: Build JARVIS APK

on:
  push:
    paths:
      - '.github/workflows/android.yml'
      - 'JARVIS_Android_Project_v1_1.zip'
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Install Android SDK
        run: |
          sdkmanager "platforms;android-35" "build-tools;35.0.0"

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extract Project
        run: |
          unzip JARVIS_Android_Project_v1_1.zip -d project

      - name: Build APK
        run: |
          gradle -p project/JARVIS_Android_Project assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: JARVIS-APK
          path: project/JARVIS_Android_Project/app/build/outputs/apk/debug/app-debug.apk
