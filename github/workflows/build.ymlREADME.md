name: Build APK
on:
  workflow_dispatch:
  push:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Find project
        run: |
          if [ -f hamoksha-android.zip ]; then
            unzip -q hamoksha-android.zip -d _p
            echo "DIR=$PWD/_p/hamoksha-android" >> "$GITHUB_ENV"
          else
            echo "DIR=$PWD" >> "$GITHUB_ENV"
          fi
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Build
        working-directory: ${{ env.DIR }}
        run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: hamoksha-apk
          path: ${{ env.DIR }}/app/build/outputs/apk/debug/app-debug.apk
