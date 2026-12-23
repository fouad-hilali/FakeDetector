# FakeDetector
FakeDetector
name: Build Android APK

on:
  workflow_dispatch:
  push:
    branches: [ main, master ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Récupérer le code
        uses: actions/checkout@v4

      - name: Configurer Java 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Configurer Gradle et compiler l'APK
        uses: gradle/actions/setup-gradle@v4

      - name: Générer l'APK Debug
        run: gradle assembleDebug

      - name: Sauvegarder l'APK
        uses: actions/upload-artifact@v4
        with:
          name: mon-application-apk
          path: app/build/outputs/apk/debug/app-debug.zip
