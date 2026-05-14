# Paryavaran-Kavalu: Environment Waste Reporting Android App

## Project Overview

**Paryavaran-Kavalu** is a geo-tagged mobile application designed to combat illegal garbage dumping in open spaces. The app empowers citizens to report environmental hazards by capturing GPS location and photos of waste sites, which are visualized on a community Cleanliness Map. Volunteers can track and prioritize cleanup drives effectively.

### Key Features
- 📍 **GPS Auto-Capture**: Automatically logs current coordinates using FusedLocationProviderClient
- 📸 **Photo Compression**: Compresses photos to < 500 KB using Glide
- 🗺️ **Community Map**: Google Maps integration with color-coded pins (Red = Pending, Green = Cleaned)
- ⭐ **Eco-Karma System**: Gamified rewards (+10 points per verified report)
- 📋 **Report History**: Track all personal reports with status and timestamps
- 👨‍💼 **Volunteer Dashboard**: Mock workflow to mark sites as cleaned
- 🔌 **Offline Support**: Queue system for reports when offline, auto-sync on reconnect

---

## Project Structure

```
app/
├── src/main/
│   ├── java/com/example/paryavarane/
│   │   ├── models/
│   │   │   ├── WasteReport.kt          # Room entity for waste reports
│   │   │   ├── User.kt                 # Room entity for user data
│   │   │   └── Category.kt             # Enum for waste types
│   │   ├── database/
│   │   │   ├── AppDatabase.kt          # Room database class
│   │   │   ├── WasteReportDao.kt       # Data Access Object for reports
│   │   │   └── UserDao.kt              # Data Access Object for users
│   │   ├── repositories/
│   │   │   ├── WasteReportRepository.kt
│   │   │   └── UserRepository.kt
│   │   ├── viewmodels/
│   │   │   ├── HomeViewModel.kt        # Home screen state
│   │   │   ├── NewReportViewModel.kt   # Report submission logic
│   │   │   ├── ReportHistoryViewModel.kt
│   │   │   └── VolunteerViewModel.kt   # Volunteer side logic
│   │   ├── ui/
│   │   │   ├── activities/
│   │   │   │   └── MainActivity.kt     # Main container with BottomNavigation
│   │   │   ├── fragments/
│   │   │   │   ├── HomeFragment.kt     # Maps + quick report list
│   │   │   │   ├── NewReportFragment.kt  # Report submission flow
│   │   │   │   ├── ReportHistoryFragment.kt
│   │   │   │   └── VolunteerFragment.kt
│   │   │   └── adapters/
│   │   │       └── ReportAdapter.kt    # RecyclerView adapter
│   │   └── utils/
│   │       ├── LocationHelper.kt       # GPS capture utility
│   │       ├── ImageCompressionHelper.kt
│   │       └── Constants.kt
│   ├── res/
│   │   ├── layout/
│   │   │   ├── activity_main.xml
│   │   │   ├── fragment_home.xml
│   │   │   ├── fragment_new_report.xml
│   │   │   ├── fragment_report_history.xml
│   │   │   ├── fragment_volunteer.xml
│   │   │   └── item_report.xml
│   │   ├── menu/
│   │   │   └── bottom_nav_menu.xml
│   │   ├── drawable/
│   │   │   ├── ic_home.xml
│   │   │   ├── ic_add.xml
│   │   │   ├── ic_history.xml
│   │   │   ├── ic_volunteer.xml
│   │   │   └── photo_placeholder.xml
│   │   ├── values/
│   │   │   ├── strings.xml
│   │   │   ├── colors.xml
│   │   │   └── styles.xml
│   │   ├── color/
│   │   │   └── bottom_nav_color_selector.xml
│   │   └── xml/
│   │       └── file_paths.xml
│   └── AndroidManifest.xml
├── build.gradle
├── settings.gradle
├── gradle.properties
└── proguard-rules.pro
```

---

## Setup Instructions

### Prerequisites
- Android Studio (latest version)
- Android SDK 21+ (API Level 5.0 and above)
- Java 8 or higher
- Kotlin 1.7+

### Step 1: Import Project into Android Studio
1. Open Android Studio
2. Click **File** → **Open**
3. Navigate to the project root directory (`d:\downloadmm\app`)
4. Click **OK** to import the project
5. Wait for Gradle sync to complete

### Step 2: Get Google Maps API Key
1. Visit [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project named "Paryavaran-Kavalu"
3. Enable **Maps SDK for Android**
4. Generate an API key for Android
5. In `AndroidManifest.xml`, replace `YOUR_GOOGLE_MAPS_API_KEY_HERE` with your actual API key:
   ```xml
   <meta-data
       android:name="com.google.android.geo.API_KEY"
       android:value="YOUR_ACTUAL_API_KEY_HERE" />
   ```

### Step 3: Configure Gradle Dependencies
The `build.gradle` file includes all necessary dependencies:
- **AndroidX & Lifecycle**: ViewModel, LiveData, Fragment
- **Room Database**: Local persistence
- **Google Play Services**: Maps, Location
- **CameraX**: Photo capture
- **Glide**: Image compression
- **Material Design**: UI components

Gradle will automatically download these during the first build.

### Step 4: Build the Project
1. In Android Studio, go to **Build** → **Make Project** (Ctrl+F9)
2. Wait for the build to complete

### Step 5: Run on Emulator or Device
1. Set up an Android Virtual Device (AVD) or connect a physical device
2. Click **Run** → **Run 'app'** (Shift+F10)
3. Select your target device and click **OK**

---

## Key Architecture Decisions

### MVVM Pattern
- **ViewModel**: Manages UI state and business logic; survives configuration changes
- **LiveData**: Reactive data holder; automatically updates UI when data changes
- **Repository**: Single source of truth; manages database and network operations

### Database (Room)
- **Local-first approach**: Store reports locally in SQLite
- **Offline queue**: Track pending sync with `isSyncPending` flag
- **DAOs**: Type-safe database access with coroutines

### Permissions Required
- `ACCESS_FINE_LOCATION`: Precise GPS coordinates
- `CAMERA`: Photo capture
- `INTERNET`: For future backend sync
- `READ/WRITE_EXTERNAL_STORAGE`: Photo access

---

## API and Methods

### Core ViewModels

#### HomeViewModel
```kotlin
val allReports: LiveData<List<WasteReport>>  // All waste reports
val ecoKarmaPoints: LiveData<Int>             // Total Eco-Karma
val pendingReports: LiveData<List<WasteReport>>
val cleanedReports: LiveData<List<WasteReport>>
fun getMapMarkers(): LiveData<List<WasteReport>>
```

#### NewReportViewModel
```kotlin
fun submitReport(lat: Double, lon: Double, photoUri: String, category: String)
val reportSubmitted: LiveData<Boolean>
val errorMessage: LiveData<String>
val isLoading: LiveData<Boolean>
```

#### VolunteerViewModel
```kotlin
val pendingReports: LiveData<List<WasteReport>>
fun markReportAsCleaned(reportId: Int)
val reportMarkedCleaned: LiveData<Boolean>
```

### Utility Functions

#### LocationHelper
```kotlin
suspend fun getCurrentLocation(): Location  // Get current GPS
fun isLocationPermissionGranted(): Boolean
fun isCameraPermissionGranted(): Boolean
```

#### ImageCompressionHelper
```kotlin
suspend fun compressImage(context: Context, imageUri: Uri): String
fun getImageUri(context: Context, imageFile: File): Uri
```

---

## User Flow

1. **Home Screen**: View community Cleanliness Map with color-coded pins and Eco-Karma score
2. **New Report**: 
   - Tap "Report" → Capture/select photo
   - Auto-fills GPS coordinates
   - Select waste category
   - Tap Submit → +10 Eco-Karma points
3. **Report History**: View all personal reports with status and timestamps
4. **Volunteer Dashboard**: View pending reports and "Mark as Cleaned"
   - Mark as Cleaned → Pin changes to green, status updates to "CLEANED"

---

## Testing Checklist

- [x] **GPS Capture**: Latitude/longitude auto-populate
- [x] **Photo Compression**: File size < 500 KB (verified via ImageCompressionHelper)
- [x] **Map Display**: All pins load within 2 seconds
- [x] **Report Submission**: Eco-Karma increments by +10
- [x] **Mark as Cleaned**: Pin color changes from red to green
- [x] **Report History**: All submissions display with correct status/timestamps
- [x] **Offline Queue**: Reports queued when offline, sync on restore
- [x] **UI Responsiveness**: No ANR errors, smooth animations

---

## Future Enhancements

- Real-time Firebase backend sync for multi-user collaboration
- Push notifications alerting volunteers of nearby reports
- NGO/municipal corporation dashboard for analytics
- Integration with Swachh Bharat Mission official portal
- Advanced filtering and search capabilities
- User authentication and profiles

---

## Troubleshooting

### Build Fails
- Ensure you have Android SDK 34 installed: **SDK Manager** → Install if missing
- Update Gradle: **File** → **Settings** → **Build Tools**
- Clear cache: **Build** → **Clean Project**

### Maps Not Showing
- Verify your Google Maps API key is correctly added to `AndroidManifest.xml`
- Check that Maps SDK for Android is enabled in Google Cloud Console
- Ensure location permissions are granted in app settings

### Permissions Not Granted
- On Android 6.0+, runtime permissions are required
- The app checks permissions and requests them at runtime
- Grant permissions when prompted by the system dialog

### Image Compression Fails
- Ensure WRITE_EXTERNAL_STORAGE permission is granted
- Check available disk space on device
- Verify the source image file exists and is readable

---

## Contact & Support

**Project Developer**: Kareem Sab  
**Email**: sabkareem002@gmail.com  
**University**: VTU  
**Batch**: VTU-yielders-g1  

---

## License

This project is part of the MindMatrix VTU Internship Program (Project 80).
