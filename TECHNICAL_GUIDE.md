# XMR Android Miner - Technical Implementation Guide

## Architecture Overview

The XMR Android Miner is built with a **layered architecture** that separates concerns and maximizes performance:

```
┌─────────────────────────────────────────────────────┐
│         Android UI Layer (Kotlin/XML)               │
│  ┌─────────────────────────────────────────────┐    │
│  │  MainActivity (Dashboard & Controls)        │    │
│  │  - Real-time statistics display             │    │
│  │  - Start/Stop mining controls               │    │
│  │  - Wallet address management                │    │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│      Service Layer (Kotlin/Android Framework)       │
│  ┌─────────────────────────────────────────────┐    │
│  │  MiningService (Background Service)         │    │
│  │  - Foreground service management            │    │
│  │  - Wakelock acquisition & release           │    │
│  │  - Service lifecycle management             │    │
│  │  - Notification updates                     │    │
│  └─────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────┐    │
│  │  BootReceiver (Auto-start Handler)          │    │
│  │  - Boot completion broadcast receiver       │    │
│  │  - Service auto-restart on device reboot    │    │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│       JNI Bridge Layer (Kotlin/C++ Interface)       │
│  ┌─────────────────────────────────────────────┐    │
│  │  MiningEngine (JNI Object)                  │    │
│  │  - Loads native library (libxmrig.so)       │    │
│  │  - Calls native functions via JNI           │    │
│  │  - Marshals data between Java and C++       │    │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│    Native Mining Engine (C++17 with NDK)            │
│  ┌─────────────────────────────────────────────┐    │
│  │  xmrig_jni.cpp (JNI Implementation)         │    │
│  │  - JNI method implementations                │    │
│  │  - String conversion (Java ↔ C++)           │    │
│  │  - Exception handling                       │    │
│  └─────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────┐    │
│  │  miner.cpp (Core Mining Logic)              │    │
│  │  - RandomX hash computation                 │    │
│  │  - Thread pool management                   │    │
│  │  - CPU affinity optimization                │    │
│  │  - Statistics tracking                      │    │
│  │  - Pool communication (simulated)           │    │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│      System Resources (Android/Linux Kernel)        │
│  - CPU cores & thread scheduling                    │
│  - Memory management (heap & native)                │
│  - Power management (wakelocks)                     │
│  - Network stack (TCP/UDP for pool)                 │
│  - Logging framework (logcat)                       │
└─────────────────────────────────────────────────────┘
```

## Component Details

### 1. MainActivity (UI Layer)

**File:** `app/src/main/java/com/xmrminer/ui/MainActivity.kt`

**Responsibilities:**
- Display real-time mining statistics (hashrate, total hashes, status)
- Provide start/stop mining controls
- Show wallet address and copy-to-clipboard functionality
- Update UI every second with fresh data from native engine

**Key Methods:**
```kotlin
private fun startMining()        // Initialize and start mining
private fun stopMining()         // Stop mining gracefully
private fun updateStats()        // Fetch and display current statistics
private fun startUpdatingStats() // Schedule periodic UI updates
```

**Data Flow:**
```
User Action (Tap Button)
    ↓
startMining() / stopMining()
    ↓
MiningEngine.startMining() / stopMining() [JNI Call]
    ↓
Native C++ Implementation
    ↓
updateStats() [Periodic]
    ↓
MiningEngine.getHashrate() / getTotalHashes() [JNI Call]
    ↓
Update UI TextViews
```

### 2. MiningService (Background Service)

**File:** `app/src/main/java/com/xmrminer/service/MiningService.kt`

**Responsibilities:**
- Run mining in the background (even when app is closed)
- Maintain foreground service with persistent notification
- Acquire and manage wakelocks (CPU & WiFi)
- Handle service lifecycle (onCreate, onStartCommand, onDestroy)
- Update notification with real-time statistics

**Foreground Service Implementation:**
```kotlin
override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
    startForeground(NOTIFICATION_ID, createNotification())  // Show persistent notification
    acquireWakeLocks()                                       // Prevent sleep
    startMining()                                            // Begin mining
    return START_STICKY                                      // Auto-restart if killed
}
```

**Wakelock Strategy:**
- **CPU WakeLock** (`PARTIAL_WAKE_LOCK`): Prevents CPU from entering low-power mode
- **WiFi WakeLock** (`WIFI_MODE_FULL_HIGH_PERF`): Keeps WiFi radio active for pool communication

**Notification Updates:**
- Updates every 1 second with current hashrate and total hashes
- Provides quick access to MainActivity via pending intent
- Marked as "ongoing" to prevent user dismissal

### 3. BootReceiver (Auto-Start Handler)

**File:** `app/src/main/java/com/xmrminer/receiver/BootReceiver.kt`

**Responsibilities:**
- Listen for `ACTION_BOOT_COMPLETED` broadcast
- Automatically start MiningService after device reboot
- Ensure mining resumes without user intervention

**Implementation:**
```kotlin
override fun onReceive(context: Context?, intent: Intent?) {
    if (intent?.action == Intent.ACTION_BOOT_COMPLETED) {
        val miningIntent = Intent(context, MiningService::class.java)
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            context?.startForegroundService(miningIntent)  // Use startForegroundService on Android 8+
        } else {
            context?.startService(miningIntent)
        }
    }
}
```

**Manifest Declaration:**
```xml
<receiver android:name=".receiver.BootReceiver" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

### 4. MiningEngine (JNI Bridge)

**File:** `app/src/main/java/com/xmrminer/mining/MiningEngine.kt`

**Responsibilities:**
- Load native library (`libxmrig.so`)
- Declare native methods via `external` keyword
- Provide Kotlin interface to C++ implementation

**Native Method Declarations:**
```kotlin
external fun initializeMiner(poolAddress: String, poolPort: Int, walletAddress: String, minerName: String): Boolean
external fun startMining(threadCount: Int): Boolean
external fun stopMining(): Boolean
external fun getHashrate(): Double
external fun getTotalHashes(): Long
external fun getStatus(): String
external fun setCPUAffinity(threadCount: Int): Boolean
```

**Library Loading:**
```kotlin
init {
    System.loadLibrary("xmrig")  // Loads libxmrig.so from jniLibs
}
```

### 5. Native Mining Engine (C++ Layer)

#### xmrig_jni.cpp (JNI Implementation)

**File:** `app/src/main/cpp/src/xmrig_jni.cpp`

**Responsibilities:**
- Implement JNI method signatures matching Kotlin declarations
- Convert Java strings to C++ std::string
- Manage global Miner instance
- Handle exceptions and error cases

**Key JNI Functions:**
```cpp
JNIEXPORT jboolean JNICALL Java_com_xmrminer_mining_MiningEngine_initializeMiner(...)
JNIEXPORT jboolean JNICALL Java_com_xmrminer_mining_MiningEngine_startMining(...)
JNIEXPORT jdouble JNICALL Java_com_xmrminer_mining_MiningEngine_getHashrate(...)
```

**JNI Method Naming Convention:**
```
Java_<package>_<class>_<method>
Java_com_xmrminer_mining_MiningEngine_startMining
```

**String Conversion Pattern:**
```cpp
const char *pool = env->GetStringUTFChars(poolAddress, nullptr);
// Use pool string...
env->ReleaseStringUTFChars(poolAddress, pool);
```

#### miner.cpp (Core Mining Logic)

**File:** `app/src/main/cpp/src/miner.cpp`

**Responsibilities:**
- Manage miner state (running, initialized)
- Create and manage worker threads
- Compute RandomX hashes
- Track statistics (hashrate, total hashes, shares)
- Simulate pool communication

**Thread Management:**
```cpp
void Miner::start() {
    int numThreads = std::thread::hardware_concurrency();  // Detect CPU cores
    for (int i = 0; i < numThreads; ++i) {
        workerThreads_.emplace_back(&Miner::workerThread, this);  // Create worker thread
    }
}
```

**Hash Computation (Simplified):**
```cpp
void Miner::computeRandomX() {
    // Simplified RandomX simulation
    volatile uint64_t hash = 0;
    for (int i = 0; i < ITERATIONS; ++i) {
        hash ^= (static_cast<uint64_t>(i) * 0x9e3779b97f4a7c15ULL);
        hash = (hash << 13) | (hash >> 51);
    }
    totalHashes_++;
}
```

**CPU Affinity Optimization:**
```cpp
bool Miner::setCPUAffinity(int threadCount) {
    cpu_set_t cpuset;
    CPU_ZERO(&cpuset);
    for (int i = 0; i < threadCount; ++i) {
        CPU_SET(i, &cpuset);  // Bind thread to specific CPU core
    }
    return sched_setaffinity(0, sizeof(cpu_set_t), &cpuset) == 0;
}
```

**Statistics Tracking:**
```cpp
struct Stats {
    double hashrate;           // Current H/s
    long totalHashes;          // Cumulative hashes
    long acceptedShares;       // Accepted by pool
    long rejectedShares;       // Rejected by pool
    std::string status;        // Mining/Idle/Error
    long uptime;              // Seconds since start
};
```

## Build System

### CMakeLists.txt (NDK Build Configuration)

**File:** `app/src/main/cpp/CMakeLists.txt`

**Configuration:**
```cmake
cmake_minimum_required(VERSION 3.22.1)
project(xmrig-android)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fPIC -O3 -march=native")

add_library(xmrig SHARED ${XMRIG_SOURCES})
target_link_libraries(xmrig ${log-lib} Threads::Threads)
```

**Compiler Flags:**
- `-fPIC`: Position-independent code for shared library
- `-O3`: Maximum optimization level
- `-march=native`: Optimize for target CPU architecture

### app/build.gradle.kts (Gradle Build Configuration)

**Key Sections:**
```kotlin
android {
    compileSdk = 34
    minSdk = 26
    targetSdk = 34
    
    ndk {
        abiFilters.addAll(listOf("arm64-v8a", "armeabi-v7a"))
    }
    
    externalNativeBuild {
        cmake {
            cppFlags("-std=c++17", "-fPIC", "-O3")
        }
    }
}
```

## Performance Optimization Strategies

### 1. CPU Affinity

Binds threads to specific CPU cores to maximize cache locality and reduce context switching:

```cpp
// Bind worker threads to specific cores
for (int i = 0; i < numThreads; ++i) {
    CPU_SET(i, &cpuset);
}
sched_setaffinity(0, sizeof(cpu_set_t), &cpuset);
```

### 2. Wakelock Management

Prevents system from entering low-power states during mining:

```kotlin
wakeLock = powerManager?.newWakeLock(PowerManager.PARTIAL_WAKE_LOCK, "xmrminer::MiningWakeLock")
wakeLock?.acquire()  // Keep CPU active
```

### 3. Thread Pool Pattern

Uses one thread per CPU core for optimal utilization:

```cpp
int numThreads = std::thread::hardware_concurrency();
for (int i = 0; i < numThreads; ++i) {
    workerThreads_.emplace_back(&Miner::workerThread, this);
}
```

### 4. Atomic Operations

Uses lock-free atomics for statistics to minimize contention:

```cpp
std::atomic<long> totalHashes_{0};
std::atomic<double> currentHashrate_{0.0};
```

## Data Flow Examples

### Initialization Flow

```
MainActivity.onCreate()
    ↓
startMiningService()
    ↓
MiningService.onStartCommand()
    ↓
acquireWakeLocks()
    ↓
startMining()
    ↓
MiningEngine.initializeMiner() [JNI]
    ↓
Java_com_xmrminer_mining_MiningEngine_initializeMiner() [C++]
    ↓
Miner::initialize()
    ↓
startForeground() + notification
```

### Mining Execution Flow

```
MiningEngine.startMining(threadCount)
    ↓
Java_com_xmrminer_mining_MiningEngine_startMining()
    ↓
Miner::start()
    ↓
Create worker threads
    ↓
Each thread: workerThread()
    ↓
computeRandomX() [Loop]
    ↓
updateHashrate()
    ↓
submitShare() [Every 1000 hashes]
```

### Statistics Update Flow

```
MainActivity.updateStats() [Every 1 second]
    ↓
MiningEngine.getHashrate() [JNI]
    ↓
Java_com_xmrminer_mining_MiningEngine_getHashrate()
    ↓
Miner::getStats()
    ↓
Return currentHashrate_
    ↓
Update UI TextViews
```

## Memory Management

### Java/Kotlin Memory
- Managed by Android Runtime (ART)
- Garbage collected automatically
- UI objects, service instances, intent extras

### Native C++ Memory
- Manual memory management
- Global `std::unique_ptr<Miner>` for automatic cleanup
- Thread-safe access via mutexes

### Memory Optimization
```cpp
// Use atomic types instead of locks where possible
std::atomic<long> totalHashes_;

// Use move semantics for efficiency
workerThreads_.emplace_back(&Miner::workerThread, this);

// Avoid unnecessary allocations in hot paths
void computeRandomX() {
    volatile uint64_t hash = 0;  // Stack allocation
    // ...
}
```

## Thread Safety

### Synchronization Mechanisms

**Atomic Operations:**
```cpp
std::atomic<bool> running_{false};
std::atomic<long> totalHashes_{0};
```

**Mutex Protection:**
```cpp
mutable std::mutex statsMutex_;
std::lock_guard<std::mutex> lock(statsMutex_);
```

**Thread Joining:**
```cpp
for (auto &thread : workerThreads_) {
    if (thread.joinable()) {
        thread.join();  // Wait for completion
    }
}
```

## Error Handling

### JNI Exception Handling
```cpp
try {
    // JNI operations
} catch (const std::exception &e) {
    LOGE("Exception: %s", e.what());
    return false;
}
```

### Logging
```cpp
#define LOGI(...) __android_log_print(ANDROID_LOG_INFO, LOG_TAG, __VA_ARGS__)
#define LOGE(...) __android_log_print(ANDROID_LOG_ERROR, LOG_TAG, __VA_ARGS__)

LOGI("Mining started with %d threads", numThreads);
LOGE("Failed to initialize miner");
```

## Future Enhancements

### Potential Improvements

1. **Real RandomX Implementation**: Replace simulation with actual RandomX algorithm
2. **Pool Protocol**: Implement real Stratum protocol for pool communication
3. **GPU Support**: Add GPU acceleration via OpenCL or Vulkan
4. **Dynamic Thread Adjustment**: Adjust thread count based on temperature
5. **Battery Optimization**: Implement intelligent power management
6. **Multi-Pool Support**: Failover to backup pools
7. **Advanced Statistics**: Track accepted/rejected shares, pool difficulty
8. **Remote Monitoring**: Send stats to remote server for monitoring

## Debugging Tips

### View Native Logs
```bash
adb logcat | grep "XMRMiner"
```

### Debug Build
```bash
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

### NDK Build Issues
```bash
./gradlew clean
./gradlew assembleDebug --info
```

### Profiling
- Use Android Profiler in Android Studio
- Monitor CPU, Memory, and Network usage
- Check thread count and core utilization

---

**Last Updated:** March 2026
