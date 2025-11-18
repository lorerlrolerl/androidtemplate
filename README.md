# React Native Android Template

A production-ready React Native template for Android development with TypeScript, build scripts, and best practices.

## Features

- ✅ TypeScript support
- ✅ Automated APK build scripts
- ✅ Icon regeneration from SVG
- ✅ Clean project structure
- ✅ Dark mode support
- ✅ Comprehensive .gitignore
- ✅ Build configuration optimized for release

## Quick Start

### Prerequisites

#### 1. Install Node.js (>= 18)
```bash
# On Ubuntu/Debian
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verify installation
node --version
npm --version
```

#### 2. Install Java JDK 17
```bash
# On Ubuntu/Debian
sudo apt update
sudo apt install openjdk-17-jdk

# Verify installation
java -version
```

#### 3. Install Android Studio

1. Download Android Studio from [developer.android.com](https://developer.android.com/studio)
2. Install Android Studio and during setup, install:
   - Android SDK
   - Android SDK Platform
   - Android Virtual Device (AVD)
   - SDK Build Tools

#### 4. Configure Android Environment Variables

Add to your `~/.bashrc` or `~/.zshrc`:
```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
```

Then reload:
```bash
source ~/.bashrc  # or source ~/.zshrc
```

Verify:
```bash
echo $ANDROID_HOME
adb version
```

### Installation

1. **Copy this template to your project directory:**
   ```bash
   cp -r androidtemplate myapp
   cd myapp
   ```

2. **Update package.json:**
   - Change `name` to your app name
   - Update `version` if needed

3. **Update app.json:**
   - Change `name` and `displayName` to your app name

4. **Update Android package name:**
   - Edit `android/app/build.gradle`: Change `namespace` and `applicationId`
   - Update Java/Kotlin package structure in `android/app/src/main/java/`

5. **Install dependencies:**
   ```bash
   npm install
   ```

6. **Set up Android device/emulator:**

   **Option A: Physical Device**
   - Enable Developer Options on your Android phone
   - Enable USB Debugging
   - Connect via USB
   - Select "File transfer" or "Android Auto" when prompted
   - Verify connection: `adb devices`

   **Option B: Android Emulator**
   - Open Android Studio
   - Tools → Device Manager → Create Device
   - Start the emulator

## Building APK

### Quick Build

```bash
npm run build:apk
```

This will:
1. Clean previous builds
2. Bundle JavaScript
3. Build debug APK
4. Copy APK to `android/apk/` with timestamp

### Manual Build

```bash
# Clean
npm run clean

# Bundle JavaScript
npx react-native bundle \
  --platform android \
  --dev false \
  --entry-file index.js \
  --bundle-output android/app/src/main/assets/index.android.bundle \
  --assets-dest android/app/src/main/res

# Build APK
cd android
./gradlew assembleDebug
cd ..
```

## Installing APK on Your Phone

### Using ADB

```bash
# Install APK
adb install -r android/apk/YourApp-debug-*.apk

# Or if multiple devices
adb -s <device-id> install -r android/apk/YourApp-debug-*.apk
```

### Troubleshooting ADB

- **Device not found**: Enable USB debugging and select "File transfer" mode
- **Permission denied**: Check USB debugging is enabled
- **Multiple devices**: Use `adb devices` to list devices, then use `-s <device-id>`

## App Icons

### Generate Icons from SVG

1. Create `assets/icon.svg` with your app icon
2. Install icon conversion tool:
   ```bash
   sudo apt install librsvg2-bin
   ```
3. Run the script:
   ```bash
   bash scripts/regenerate-icons.sh
   ```
4. Rebuild your app:
   ```bash
   npm run clean && npm run build:apk
   ```

## Project Structure

```
androidtemplate/
├── android/              # Android native code
│   ├── app/
│   │   ├── build.gradle  # App build configuration
│   │   └── src/
│   └── build.gradle      # Project build configuration
├── scripts/              # Build and utility scripts
│   ├── build-apk.sh     # APK build script
│   └── regenerate-icons.sh  # Icon generation script
├── App.tsx              # Main app component
├── index.js             # Entry point
├── package.json         # Dependencies and scripts
├── tsconfig.json        # TypeScript configuration
└── README.md           # This file
```

## Available Scripts

- `npm start` - Start Metro bundler
- `npm run android` - Run on connected device/emulator
- `npm run build:apk` - Build debug APK
- `npm run clean` - Clean build artifacts
- `npm run clean:all` - Clean everything including node_modules
- `npm run lint` - Run ESLint
- `npm test` - Run tests

## Customization

### Changing App Name

1. Update `package.json`: `name` field
2. Update `app.json`: `name` and `displayName`
3. Update `android/app/build.gradle`: `namespace` and `applicationId`
4. Update Java/Kotlin package structure

### Adding Dependencies

```bash
npm install <package-name>
```

For native modules, you may need to:
```bash
cd android
./gradlew clean
cd ..
npm run android
```

## Troubleshooting

### Build Errors

- **"Unable to strip libraries" warning**: This is harmless and can be ignored. The NDK configuration in `build.gradle` suppresses this.

- **"SDK location not found"**: Set `ANDROID_HOME` environment variable

- **"Command not found: adb"**: Add Android SDK platform-tools to PATH

### App Icon Not Showing

1. Uninstall old app: `adb uninstall <package.name>`
2. Regenerate icons: `bash scripts/regenerate-icons.sh`
3. Clean and rebuild: `npm run clean && npm run build:apk`
4. Reinstall: `adb install -r android/apk/*.apk`

### Metro Bundler Issues

```bash
npm run clean:all
npm install
npm start -- --reset-cache
```

## License

This template is provided as-is for use in your projects.
