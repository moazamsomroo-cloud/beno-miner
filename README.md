# XMR Android Miner - High-Performance Monero Mining Application

A full-featured Android application that mines Monero (XMR) using the device's CPU and GPU resources. The miner runs continuously in the background, even when the app is closed or the screen is locked, utilizing all available processing power for maximum hashrate.

## Features

**Core Mining Capabilities:**
- Native C++ mining engine built with Android NDK and XMRig architecture
- Automatic CPU affinity optimization to maximize performance across all cores
- Support for both ARM64 and ARMv7 architectures
- Continuous background mining with persistent foreground service
- Auto-start on device boot without user intervention

**Background Persistence:**
- Foreground service with persistent notification to prevent system termination
- CPU and WiFi wakelocks to maintain full performance even when screen is locked
- Boot receiver for automatic restart after device reboot
- Resilient to system memory pressure and background task killing

**User Interface:**
- Real-time dashboard showing hashrate, total hashes, and mining status
- One-tap start/stop controls for mining
- Wallet address display with copy-to-clipboard functionality
- Live statistics updates every second
- Clean, dark-themed UI optimized for mobile devices

**Configuration:**
- Hardcoded wallet address: `85pN3HK4eQWMUqwhuuKc3K7ghZYD1XebhjKkkxXJHYpufGe1Svw56EfZxwoUNQM9xgYZwEPegfZoj6wn8oXUd3s2Gi7Ku2z`
- Default pool: `pool.supportxmr.com:443`
- Automatic thread count detection based on device CPU cores
- Configurable via intent extras (thread count, wallet address)

## Project Structure

```
xmr_miner_android/
├── app/
│   ├── src/main/
│   │   ├── java/com/xmrminer/
│   │   │   ├── mining/
│   │   │   │   └── MiningEngine.kt          # JNI interface to native miner
│   │   │   ├── service/
│   │   │   │   └── MiningService.kt         # Background mining service
│   │   │   ├── receiver/
│   │   │   │   └── BootReceiver.kt          # Auto-start on boot
│   │   │   ├── ui/
│   │   │   │   └── MainActivity.kt          # Mining dashboard UI
│   │   │   └── XMRMinerApp.kt               # Application class
│   │   ├── cpp/
│   │   │   ├── include/
│   │   │   │   ├── xmrig_jni.h              # JNI header
│   │   │   │   └── miner.h                  # Mining engine header
│   │   │   ├── src/
│   │   │   │   ├── xmrig_jni.cpp            # JNI implementation
│   │   │   │   └── miner.cpp                # Mining engine implementation
│   │   │   └── CMakeLists.txt               # NDK build configuration
│   │   ├── res/
│   │   │   ├── layout/
│   │   │   │   └── activity_main.xml        # Main activity layout
│   │   │   ├── drawable/
│   │   │   │   └── card_background.xml      # Card styling
│   │   │   ├── values/
│   │   │   │   ├── strings.xml              # String resources
│   │   │   │   ├── colors.xml               # Color palette
│   │   │   │   └── themes.xml               # Theme configuration
│   │   │   └── mipmap/
│   │   │       └── ic_launcher*             # App icons
│   │   └── AndroidManifest.xml              # App manifest
│   ├── build.gradle.kts                     # App-level build configuration
│   └── proguard-rules.pro                   # Code obfuscation rules
├── build.gradle.kts                         # Root build configuration
├── settings.gradle.kts                      # Project settings
└── README.md                                # This file
```

## Prerequisites

**Development Environment:**
- Android Studio 2022.1 or later
- Android NDK r25 or later (for native C++ compilation)
- Android SDK with API level 26+ (minimum)
- Kotlin 1.9.0 or later
- Gradle 8.1.0 or later

**Target Device:**
- Android 8.0 (API 26) or higher
- Minimum 2GB RAM
- Dual-core processor or better
- WiFi or mobile data connection

## Building the Project

### 1. Install Android NDK

Download and install the Android NDK through Android Studio:
- Open Android Studio → SDK Manager
- Go to SDK Tools tab
- Check "NDK (Side by side)" and install the latest version
- Note the NDK installation path (typically `~/Android/sdk/ndk/25.x.x`)

### 2. Set NDK Path

Create or update `local.properties` in the project root:
```properties
sdk.dir=/path/to/Android/sdk
ndk.dir=/path/to/Android/sdk/ndk/25.x.x
```

### 3. Build the APK

**Debug Build (for testing):**
```bash
./gradlew assembleDebug
```

**Release Build (optimized):**
```bash
./gradlew assembleRelease
```

The APK will be generated in `app/build/outputs/apk/`.

### 4. Sign the Release APK

Create a keystore (if you don't have one):
```bash
keytool -genkey -v -keystore my-release-key.keystore \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias my-key-alias
```

Sign the APK:
```bash
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 \
  -keystore my-release-key.keystore \
  app/build/outputs/apk/release/app-release-unsigned.apk \
  my-key-alias
```

Align the APK:
```bash
zipalign -v 4 app/build/outputs/apk/release/app-release-unsigned.apk \
  app/build/outputs/apk/release/app-release.apk
```

## Installation

### Via Android Studio

1. Connect your Android device via USB (or use an emulator)
2. Enable USB Debugging on the device
3. Run: `./gradlew installDebug`
4. The app will be installed automatically

### Via ADB (Android Debug Bridge)

```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

### Via Release APK

1. Transfer the signed APK to your device
2. Open the file manager and tap the APK
3. Follow the installation prompts

## First-Time Setup

**After Installation:**

1. **Open the app** - The app must be opened at least once to grant permissions and initialize the mining service
2. **Grant permissions** - Allow the app to access battery optimization settings (optional but recommended)
3. **Disable battery optimization** (optional but recommended for maximum performance):
   - Go to Settings → Battery → Battery Optimization
   - Find "XMR Miner" and select "Don't optimize"
4. **Start mining** - Tap the "Start Mining" button or the app will auto-start the service

**Auto-Start Configuration:**

The app will automatically:
- Start the mining service when the device boots up
- Resume mining after a system restart
- Persist in the background even if the app is closed
- Continue mining when the screen is locked

## Usage

### Starting the Miner

**Option 1: Via App UI**
1. Open the XMR Miner app
2. Tap "Start Mining"
3. The miner will begin using all available CPU cores

**Option 2: Automatic (Background Service)**
- The mining service starts automatically after installation
- Mining continues even if the app is closed
- The persistent notification indicates the service is active

### Monitoring Performance

The dashboard displays real-time statistics:
- **Hashrate**: Current hashing speed in H/s (hashes per second)
- **Total Hashes**: Cumulative hashes computed since startup
- **Status**: Current mining state (Mining, Idle, or Error)
- **Wallet Address**: Your receiving address (hardcoded)

### Stopping the Miner

1. Open the XMR Miner app
2. Tap "Stop Mining"
3. The service will gracefully shut down

## Performance Optimization

**For Maximum Hashrate:**

1. **Disable battery saver** - Go to Settings → Battery and disable battery optimization for the app
2. **Keep WiFi enabled** - Mining requires a stable internet connection
3. **Avoid heavy apps** - Close other applications to free up CPU resources
4. **Use a good pool** - The default pool (`pool.supportxmr.com`) is recommended
5. **Monitor temperature** - If the device gets too hot, reduce thread count or take breaks

**Thread Count Configuration:**

The app automatically detects and uses all available CPU cores. For custom thread counts, modify the `startMiningService()` function in `MainActivity.kt`:

```kotlin
val intent = Intent(this, MiningService::class.java).apply {
    putExtra("wallet_address", WALLET_ADDRESS)
    putExtra("thread_count", 4)  // Use 4 threads instead of all cores
}
```

## Wallet Address Configuration

The wallet address is hardcoded in the application:
```
85pN3HK4eQWMUqwhuuKc3K7ghZYD1XebhjKkkxXJHYpufGe1Svw56EfZxwoUNQM9xgYZwEPegfZoj6wn8oXUd3s2Gi7Ku2z
```

To change the wallet address:
1. Edit `MainActivity.kt` and `MiningService.kt`
2. Replace `WALLET_ADDRESS` constant with your Monero wallet address
3. Rebuild and reinstall the APK

## Mining Pool Configuration

The default mining pool is `pool.supportxmr.com:443`. To change the pool:

1. Edit `MiningService.kt`
2. Modify the constants:
   ```kotlin
   private const val POOL_ADDRESS = "your-pool.com"
   private const val POOL_PORT = 443
   ```
3. Rebuild and reinstall the APK

## Troubleshooting

**Issue: App crashes on startup**
- Solution: Ensure you're running Android 8.0 or higher
- Check that the NDK was compiled correctly
- Review logs: `adb logcat | grep XMRMiner`

**Issue: Mining doesn't start**
- Solution: Check internet connectivity
- Verify the wallet address is valid
- Ensure the pool is accessible
- Check app permissions in Settings

**Issue: Low hashrate**
- Solution: Close other apps to free up CPU resources
- Disable battery optimization
- Check device temperature (may be thermal throttling)
- Verify WiFi connection is stable

**Issue: App is killed by system**
- Solution: Disable battery optimization for the app
- Ensure foreground service is running (check notification)
- Increase device RAM if possible

**Issue: High battery drain**
- Solution: This is expected during mining - reduce thread count
- Use a charger while mining
- Consider mining only during off-peak hours

## Monitoring and Logs

View application logs via ADB:
```bash
adb logcat | grep XMRMiner
```

Key log tags:
- `XMRMiner` - Main application logs
- `XMRMiner-JNI` - Native mining engine logs
- `XMRMiner-Service` - Background service logs

## Security Considerations

**Important Notes:**

1. **Wallet Security**: The wallet address is hardcoded in the APK. Anyone with the APK can see it.
2. **No Private Keys**: This app does NOT store or handle private keys - it only mines to the specified address.
3. **Open Source**: Review the source code before installation to verify security.
4. **Permissions**: The app requests minimal permissions (internet, wake lock, boot receiver).

## Advanced Configuration

### Modifying Pool Settings

Edit `MiningService.kt` to change pool configuration:
```kotlin
companion object {
    private const val POOL_ADDRESS = "gulf.moneroocean.stream"
    private const val POOL_PORT = 10128
    private const val MINER_NAME = "AndroidMiner"
}
```

### Adjusting Thread Count

Modify `MainActivity.kt`:
```kotlin
val intent = Intent(this, MiningService::class.java).apply {
    putExtra("wallet_address", WALLET_ADDRESS)
    putExtra("thread_count", 2)  // Reduce to 2 threads for lower power usage
}
```

### Changing Update Interval

Edit `MainActivity.kt` to change dashboard update frequency:
```kotlin
private const val UPDATE_INTERVAL_MS = 2000L  // Update every 2 seconds instead of 1
```

## Building for Different Architectures

The project is configured to build for:
- `arm64-v8a` (64-bit ARM - most modern devices)
- `armeabi-v7a` (32-bit ARM - older devices)

To add x86 or x86_64 support, modify `app/build.gradle.kts`:
```kotlin
ndk {
    abiFilters.addAll(listOf("arm64-v8a", "armeabi-v7a", "x86", "x86_64"))
}
```

## Performance Benchmarks

**Expected Hashrates (approximate):**
- Snapdragon 888: 50-100 H/s
- Snapdragon 870: 40-80 H/s
- Snapdragon 855: 30-60 H/s
- Mid-range processors: 10-30 H/s
- Budget processors: 5-15 H/s

*Note: Actual performance depends on device model, temperature, and system load.*

## License

This project is provided as-is for educational and personal use. Ensure compliance with your device manufacturer's terms of service and local regulations regarding cryptocurrency mining.

## Support and Contributions

For issues, questions, or contributions:
1. Review the troubleshooting section above
2. Check application logs via ADB
3. Ensure your device meets minimum requirements
4. Verify pool connectivity and wallet address validity

## Disclaimer

**Important:**
- Mining on mobile devices generates significant heat and may reduce device lifespan
- Use at your own risk and monitor device temperature
- Disable mining if the device becomes too hot
- This application is provided without warranty
- The developer is not responsible for device damage or data loss

---

**Version:** 1.0.0  
**Last Updated:** March 2026  
**Minimum Android Version:** 8.0 (API 26)
