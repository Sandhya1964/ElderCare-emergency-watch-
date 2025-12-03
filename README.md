# ElderCare SOS 🆘

A Flutter-based emergency assistance application designed specifically for elderly users. The app provides a simple, accessible interface for seniors to quickly contact their caretaker and hospital in emergency situations with just one tap - from both their **phone** and **Samsung Galaxy Watch**.

> ✅ **Tested and Working** on Samsung Galaxy S22 + Galaxy Watch 4 Classic

## Features

### Mobile App Features

| Feature | Description |
|---------|-------------|
| **One-Tap SOS Emergency** | Large, prominent SOS button that instantly calls caretaker and sends SMS |
| **Direct Calling** | Uses ACTION_CALL to initiate calls immediately without opening dialer |
| **Automatic SMS Alert** | Sends emergency message with health data to caretaker |
| **Dual Emergency Contacts** | Store both caretaker and hospital contact information |
| **Quick Call Cards** | Tap contact cards to call caretaker or hospital directly |
| **Watch Health Display** | Shows real-time heart rate and BP from connected watch |
| **Auto SOS from Watch** | Automatically triggers emergency when watch SOS is pressed |

### Watch App Features

| Feature | Description |
|---------|-------------|
| **Large SOS Button** | 120dp circular red button, easy to tap even in emergencies |
| **Real-time Heart Rate** | Live BPM display with pulsing heart animation |
| **Blood Pressure Support** | BP data included in emergency alerts (when available) |
| **SOS Vibration Pattern** | Morse code SOS (... --- ...) haptic feedback |
| **Phone Connection Status** | Visual indicator showing if phone is connected |
| **Auto Health Sync** | Continuously syncs health data with phone app |
| **Confirmation Feedback** | Watch shows success when SOS is received by phone |

### Senior-Friendly Design
- **Extra Large UI Elements** - 20-24sp fonts, 64dp+ touch targets
- **High Contrast Theme** - Calm light theme with clear red SOS button
- **Pulsing Animations** - Visual attention-grabbing effects
- **Haptic Feedback** - Tactile confirmation on all button presses
- **Simple Navigation** - Maximum 2 taps to any action
- **Portrait Lock** - Prevents accidental rotation confusion

## Technology Stack

| Technology | Purpose |
|------------|---------|
| **Flutter 3.8+** | Mobile app UI framework |
| **Kotlin** | Android native code & Wear OS app |
| **Jetpack Compose for Wear OS** | Watch UI framework |
| **Health Services API** | Heart rate monitoring on watch |
| **Wearable Data Layer API** | Watch-phone communication |
| **SharedPreferences** | Local data persistence |
| **Platform Channels** | Native Android integration |

## Project Structure

```
eldercare_sos/
├── lib/                              # Flutter mobile app
│   ├── main.dart                     # App entry point
│   ├── models/
│   │   └── emergency_contacts.dart   # Contact data model
│   ├── navigation/
│   │   └── app_router.dart           # Route management
│   ├── screens/
│   │   ├── setup_screen.dart         # Contact configuration
│   │   └── sos_screen.dart           # Main emergency screen
│   ├── services/
│   │   ├── emergency_service.dart    # Call & SMS handling
│   │   ├── permission_service.dart   # Permission handling
│   │   ├── storage_service.dart      # SharedPreferences
│   │   └── watch_service.dart        # Watch communication
│   ├── theme/
│   │   └── app_theme.dart            # UI theme
│   └── widgets/
│       ├── sos_button.dart           # Animated SOS button
│       ├── contact_card.dart         # Contact display
│       ├── health_card.dart          # Watch health data display
│       └── senior_text_field.dart    # Accessible text input
│
├── wear/                             # Wear OS watch app
│   ├── build.gradle.kts              # Watch dependencies
│   ├── src/main/
│   │   ├── AndroidManifest.xml       # Watch permissions
│   │   ├── res/values/strings.xml    # String resources
│   │   └── kotlin/com/eldercare/eldercare_sos/
│   │       ├── presentation/
│   │       │   ├── MainActivity.kt   # Watch entry point
│   │       │   ├── SOSScreen.kt      # Watch UI
│   │       │   ├── SOSViewModel.kt   # State management
│   │       │   └── theme/Theme.kt    # Watch theme
│   │       ├── data/
│   │       │   ├── SOSData.kt        # Data model
│   │       │   ├── HealthDataManager.kt  # Heart rate
│   │       │   └── PhoneMessageClient.kt # Phone communication
│   │       └── service/
│   │           └── PhoneConnectionService.kt
│
├── android/                          # Android mobile config
│   ├── app/src/main/
│   │   ├── AndroidManifest.xml       # Mobile permissions
│   │   └── kotlin/.../
│   │       ├── MainActivity.kt       # Platform channels
│   │       └── WatchListenerService.kt # Receives watch data
│   └── settings.gradle.kts           # Includes wear module
│
└── pubspec.yaml                      # Flutter dependencies
```

## Prerequisites

- **Flutter SDK** 3.8.0 or higher
- **Android Studio** with Wear OS support
- **Samsung Galaxy Watch 4** Classic (or other Wear OS 3+ watch)
- **Android Phone** API 21+ with Bluetooth
- **USB debugging** enabled on both phone and watch

## Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd eldercare_sos
```

### 2. Install Flutter Dependencies
```bash
flutter pub get
```

### 3. Verify Setup
```bash
flutter doctor
```

---

## Running the Mobile App

### Debug Mode
```bash
# Connect your Android phone via USB
flutter run
```

### Build APK
```bash
# Debug APK
flutter build apk --debug

# Release APK
flutter build apk --release
```

**APK Location:** `build/app/outputs/flutter-apk/app-debug.apk`

---

## Running the Watch App

### Step 1: Enable Developer Mode on Galaxy Watch

1. On your **Galaxy Watch 4**, go to **Settings**
2. Tap **About watch**
3. Tap **Software information**
4. Tap **Software version** 5 times rapidly
5. You'll see "Developer mode turned on"

### Step 2: Enable ADB Debugging

1. Go to **Settings** > **Developer options**
2. Turn on **ADB debugging**
3. Turn on **Debug over Wi-Fi** (for wireless) OR connect via USB

### Step 3: Connect Watch to Computer

**Option A: Wireless ADB with Pairing (Recommended for Galaxy Watch 4)**
```bash
# On watch: Settings > Developer options > Wireless debugging > Pair new device
# Note the Pairing code and IP:Port shown (e.g., 785586 and 192.168.1.5:45923)

# On computer - First PAIR (one-time):
adb pair 192.168.1.5:45923
# Enter the pairing code when prompted: 785586

# Then CONNECT (IP may change, use the one shown under "Debug over Wi-Fi"):
adb connect 192.168.1.5:41213
```

**Option B: USB Connection**
- Use a Galaxy Watch charging cradle with data transfer support
- Connect cradle to computer via USB

> ⚠️ **Note:** The port number changes frequently. Always check the current IP:Port on your watch under **Developer options > Wireless debugging**.

### Step 4: Verify Watch Connection
```bash
adb devices
# Should show your watch listed
```

### Step 5: Build Watch App
```bash
cd D:\nmit\sandhya\eldercare_sos

# Windows
.\gradlew :wear:assembleDebug

# Mac/Linux
./gradlew :wear:assembleDebug
```

### Step 6: Install on Watch
```bash
# Find your watch device ID
adb devices

# Install (replace DEVICE_ID with your watch IP:Port)
adb -s 192.168.1.5:41213 install build\wear\outputs\apk\debug\wear-debug.apk

# Or if only one device connected:
adb install build\wear\outputs\apk\debug\wear-debug.apk
```

> **APK Location:** `build/wear/outputs/apk/debug/wear-debug.apk`

### Step 7: Launch on Watch
- Find **ElderCare SOS** in your watch's app list
- Tap to open
- Grant permissions when prompted (Body Sensors, etc.)

---

## How Watch-Phone Integration Works

```
┌─────────────────────────────────────────────────────────────────┐
│                        EMERGENCY FLOW                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐                      ┌──────────────┐        │
│  │    WATCH     │                      │    PHONE     │        │
│  │              │   Bluetooth/WiFi     │              │        │
│  │  ┌────────┐  │  ─────────────────►  │  ┌────────┐  │        │
│  │  │  SOS   │  │   Heart Rate: 85     │  │Receives│  │        │
│  │  │ Button │  │   BP: 120/80         │  │  SOS   │  │        │
│  │  └────────┘  │   Emergency: true    │  └────────┘  │        │
│  │              │                      │      │       │        │
│  │  ❤️ 85 BPM   │  ◄─────────────────  │      ▼       │        │
│  │              │   Confirmation       │  ┌────────┐  │        │
│  │  ✓ Sent!    │                      │  │ CALL   │──┼──► 📞  │
│  │              │                      │  │Caretaker│  │        │
│  └──────────────┘                      │  └────────┘  │        │
│                                        │      │       │        │
│                                        │      ▼       │        │
│                                        │  ┌────────┐  │        │
│                                        │  │  SMS   │──┼──► 💬  │
│                                        │  │ Alert  │  │        │
│                                        │  └────────┘  │        │
│                                        └──────────────┘        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### SMS Message Format (with health data)
```
EMERGENCY! John needs help. Heart Rate: 85 BPM. BP: 120/80. Please call immediately.
```

---

## Permissions

### Mobile App Permissions
| Permission | Purpose |
|------------|---------|
| `CALL_PHONE` | Make direct emergency calls |
| `SEND_SMS` | Send emergency SMS alerts |
| `READ_PHONE_STATE` | Check call state |

### Watch App Permissions
| Permission | Purpose |
|------------|---------|
| `BODY_SENSORS` | Access heart rate sensor |
| `ACTIVITY_RECOGNITION` | Detect user activity |
| `health.READ_HEART_RATE` | Read heart rate data |
| `health.READ_BLOOD_PRESSURE` | Read BP data |
| `VIBRATE` | SOS haptic feedback |
| `WAKE_LOCK` | Keep screen on during emergency |

---

## Usage Guide

### Mobile App Setup
1. Launch **ElderCare SOS** on your phone
2. Enter your name
3. Add caretaker's name and phone number
4. Add hospital name and phone number
5. Tap **"Save & Continue"**

### Using SOS from Phone
1. Tap the large red **SOS** button
2. App automatically calls caretaker and sends SMS
3. Optionally call hospital after

### Using SOS from Watch
1. Open **ElderCare SOS** on your Galaxy Watch
2. You'll see your current heart rate
3. Tap the large **SOS** button
4. Watch vibrates SOS pattern (... --- ...)
5. Phone receives alert and triggers emergency
6. Watch shows "Alert Sent!" confirmation

### Viewing Health Data on Phone
- The phone app shows a **Health Card** with:
  - Current heart rate from watch
  - Blood pressure (if available)
  - Watch connection status
  - Last update time

---

## Important Setup Note ⚠️

**The phone app MUST be installed on the phone that is PAIRED with the watch via Galaxy Wearable.**

The watch communicates with the phone using the Wearable Data Layer API, which requires:
- Watch and phone paired via **Galaxy Wearable** app
- Both devices on same Google account
- App installed on the **paired phone** (not just any phone)

---

## Troubleshooting

### Watch Not Connecting to Phone
1. Ensure Bluetooth is enabled on both devices
2. Open **Galaxy Wearable** app on phone
3. Verify watch is paired and connected
4. **Critical:** Install app on the phone shown in Galaxy Wearable
5. Restart both watch and phone

### Heart Rate Not Showing
1. Wear watch snugly on wrist
2. Wait 30 seconds for sensor to stabilize
3. Check **Body Sensors** permission is granted
4. Try restarting the watch app

### SOS Not Triggering from Watch
1. Verify phone app is installed and running
2. Check phone is within Bluetooth range
3. Ensure permissions are granted on both devices
4. Check watch shows "Connected" status

### Gradle Build Errors
```bash
# Clean and rebuild
cd eldercare_sos
.\gradlew clean
.\gradlew :wear:assembleDebug
```

### ADB Connection Issues
```bash
# Restart ADB server
adb kill-server
adb start-server
adb devices
```

---

## License

This project is developed for educational purposes as part of NMIT coursework.

## Contributors

- Development Team - NMIT Sandhya Project

---

## Quick Reference Commands

```bash
# Run mobile app
cd eldercare_sos
flutter run

# Build mobile APK
flutter build apk --debug

# Install mobile APK on specific device
adb -s PHONE_ID install -r build\app\outputs\flutter-apk\app-debug.apk

# Build watch APK
.\gradlew :wear:assembleDebug

# Install watch APK
adb -s WATCH_IP:PORT install build\wear\outputs\apk\debug\wear-debug.apk

# Check connected devices
adb devices

# Pair with watch (one-time)
adb pair WATCH_IP:PAIR_PORT

# Connect to watch
adb connect WATCH_IP:DEBUG_PORT

# View phone logs (filter for app)
adb -s PHONE_ID logcat | findstr "eldercare\|WatchListener\|SOS"

# View watch logs
adb -s WATCH_IP:PORT logcat | findstr "SOSViewModel\|PhoneMessageClient"

# Clean build (if errors)
flutter clean
flutter pub get
.\gradlew clean
```

---

## Screenshots

### Phone App
- **Setup Screen:** Enter emergency contacts
- **SOS Screen:** Large SOS button with health data display

### Watch App
- **SOS Screen:** Heart rate + large SOS button
- **Alert Sent:** Confirmation after triggering SOS

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | Nov 2024 | Initial release with phone SOS |
| 1.1.0 | Nov 2024 | Added Galaxy Watch 4 integration |
| 1.1.1 | Nov 2024 | Fixed watch-to-phone data transfer |
