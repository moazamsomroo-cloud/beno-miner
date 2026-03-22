# XMR Android Miner - Quick Start Guide

## 5-Minute Setup

### Prerequisites
- Android Studio 2022.1+
- Android NDK r25+
- Android device with Android 8.0+

### Step 1: Download & Setup

```bash
# Clone or download the project
cd xmr_miner_android

# Set NDK path (update with your NDK location)
echo "ndk.dir=/path/to/Android/sdk/ndk/25.x.x" > local.properties
```

### Step 2: Build

```bash
# Build debug APK
./gradlew assembleDebug

# Output: app/build/outputs/apk/debug/app-debug.apk
```

### Step 3: Install

```bash
# Install on connected device
./gradlew installDebug

# Or manually:
adb install app/build/outputs/apk/debug/app-debug.apk
```

### Step 4: Run

1. Open the app on your device
2. Tap "Start Mining"
3. Watch the hashrate and statistics update in real-time
4. Mining continues even if you close the app or lock the screen

## Key Features

✅ **Automatic Background Mining** - Continues even when app is closed  
✅ **Auto-Start on Boot** - Resumes mining after device reboot  
✅ **Full CPU Utilization** - Uses all available cores  
✅ **Real-Time Dashboard** - Live hashrate and statistics  
✅ **Persistent Notification** - Shows mining status  
✅ **Hardcoded Wallet** - Your address is built-in  
✅ **No Configuration Needed** - Works out of the box  

## Wallet Address

The app mines to this address:
```
85pN3HK4eQWMUqwhuuKc3K7ghZYD1XebhjKkkxXJHYpufGe1Svw56EfZxwoUNQM9xgYZwEPegfZoj6wn8oXUd3s2Gi7Ku2z
```

To change it, edit:
- `MainActivity.kt` - Line: `WALLET_ADDRESS`
- `MiningService.kt` - Line: `WALLET_ADDRESS`

Then rebuild the APK.

## Troubleshooting

**App won't build?**
- Ensure NDK is installed: Android Studio → SDK Manager → NDK
- Check `local.properties` has correct NDK path
- Run: `./gradlew clean assembleDebug`

**App crashes on startup?**
- Ensure device is Android 8.0 or higher
- Check logcat: `adb logcat | grep XMRMiner`

**Mining not starting?**
- Check internet connection
- Verify app has internet permission
- Tap "Start Mining" button in the app

**Low hashrate?**
- Close other apps
- Disable battery optimization (Settings → Battery)
- Check device isn't thermally throttling

## Performance Tips

1. **Disable Battery Saver** - Settings → Battery → Optimization
2. **Keep WiFi On** - Required for pool communication
3. **Close Other Apps** - Frees up CPU resources
4. **Monitor Temperature** - Stop if device gets too hot
5. **Use Charger** - Mining drains battery quickly

## File Structure

```
xmr_miner_android/
├── app/src/main/
│   ├── java/com/xmrminer/
│   │   ├── mining/MiningEngine.kt       (JNI interface)
│   │   ├── service/MiningService.kt     (Background service)
│   │   ├── receiver/BootReceiver.kt     (Auto-start)
│   │   └── ui/MainActivity.kt           (Dashboard UI)
│   ├── cpp/
│   │   ├── src/miner.cpp                (Mining engine)
│   │   └── src/xmrig_jni.cpp            (JNI implementation)
│   └── res/
│       ├── layout/activity_main.xml     (UI layout)
│       └── values/                      (Resources)
├── build.gradle.kts                     (Build config)
├── README.md                            (Full documentation)
└── TECHNICAL_GUIDE.md                   (Architecture details)
```

## Build Variants

**Debug Build (for testing):**
```bash
./gradlew assembleDebug
```

**Release Build (optimized):**
```bash
./gradlew assembleRelease
```

**Install & Run:**
```bash
./gradlew installDebug
```

## Advanced Configuration

### Change Pool

Edit `MiningService.kt`:
```kotlin
private const val POOL_ADDRESS = "gulf.moneroocean.stream"
private const val POOL_PORT = 10128
```

### Adjust Thread Count

Edit `MainActivity.kt`:
```kotlin
putExtra("thread_count", 4)  // Use 4 threads instead of all cores
```

### Update Interval

Edit `MainActivity.kt`:
```kotlin
private const val UPDATE_INTERVAL_MS = 2000L  // Update every 2 seconds
```

## Monitoring

View logs in real-time:
```bash
adb logcat | grep XMRMiner
```

Key log messages:
- `Miner initialized` - Setup complete
- `Mining started` - Mining active
- `Hashrate: X.XX H/s` - Current performance
- `Share submitted` - Pool communication

## Common Issues

| Issue | Solution |
|-------|----------|
| Build fails | Check NDK installed and path in local.properties |
| App crashes | Ensure Android 8.0+, check logcat |
| Mining won't start | Check internet, verify permissions |
| Low hashrate | Close apps, disable battery saver |
| High battery drain | This is normal during mining, use charger |
| Service keeps stopping | Disable battery optimization for app |

## Next Steps

1. **Read Full Documentation** - See `README.md` for complete details
2. **Understand Architecture** - See `TECHNICAL_GUIDE.md` for technical details
3. **Customize Configuration** - Modify wallet, pool, or thread count
4. **Build Release APK** - Use `assembleRelease` for distribution
5. **Monitor Performance** - Use logcat and dashboard to track stats

## Support

- Check `README.md` troubleshooting section
- Review `TECHNICAL_GUIDE.md` for architecture details
- Use `adb logcat` to debug issues
- Verify device meets minimum requirements

---

**Ready to mine?** Tap "Start Mining" and watch your device earn XMR! 🚀

**Note:** Mining generates heat. Monitor device temperature and take breaks if needed.
