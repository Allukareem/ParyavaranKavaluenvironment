# Paryavaran-Kavalu: Quick Reference Guide

## Files Overview

### Critical Setup Steps Before Running
1. **Google Maps API Key** → `AndroidManifest.xml` (replace placeholder)
2. **Build Project** → Android Studio: Build → Make Project
3. **Run App** → Android Studio: Run → Run 'app'

---

## File-by-File Implementation Status

### ✅ Models (Complete)
| File | Purpose |
|------|---------|
| `WasteReport.kt` | Room entity for waste reports with GPS, photo, status |
| `User.kt` | Room entity for user profile and Eco-Karma tracking |
| `Category.kt` | Enum for waste types (Electronic, Plastic, Organic, Construction, Mixed) |

### ✅ Database Layer (Complete)
| File | Purpose |
|------|---------|
| `AppDatabase.kt` | Room database singleton with DAOs |
| `WasteReportDao.kt` | CRUD + query operations for reports |
| `UserDao.kt` | CRUD + increment operations for user data |
| `WasteReportRepository.kt` | Business logic layer for reports |
| `UserRepository.kt` | Business logic layer for users |

### ✅ ViewModels (Complete)
| File | Purpose |
|------|---------|
| `HomeViewModel.kt` | Manages home screen state (maps, Eco-Karma, reports) |
| `NewReportViewModel.kt` | Handles report submission with validation |
| `ReportHistoryViewModel.kt` | Lists user's past reports |
| `VolunteerViewModel.kt` | Volunteer dashboard logic (mark as cleaned) |

### ✅ UI Layer (Complete)
| File | Purpose |
|------|---------|
| `MainActivity.kt` | Main activity with BottomNavigation and fragment switching |
| `HomeFragment.kt` | Displays Google Map + Eco-Karma + recent reports |
| `NewReportFragment.kt` | 3-tap report submission (photo → category → submit) |
| `ReportHistoryFragment.kt` | RecyclerView of user's reports |
| `VolunteerFragment.kt` | Pending reports list with "Mark as Cleaned" button |
| `ReportAdapter.kt` | RecyclerView adapter for displaying reports |

### ✅ Utilities (Complete)
| File | Purpose |
|------|---------|
| `LocationHelper.kt` | GPS capture using FusedLocationProviderClient |
| `ImageCompressionHelper.kt` | Photo compression to < 500 KB with Glide |
| `Constants.kt` | App-wide constants (colors, categories, timings) |

### ✅ Resources (Complete)
| File | Purpose |
|------|---------|
| `activity_main.xml` | BottomNavigation container layout |
| `fragment_home.xml` | Home screen: map + Eco-Karma badge + reports |
| `fragment_new_report.xml` | Photo capture + category selection + submit button |
| `fragment_report_history.xml` | RecyclerView for user reports |
| `fragment_volunteer.xml` | Pending reports list |
| `item_report.xml` | Report list item layout (photo, category, status, button) |
| `bottom_nav_menu.xml` | Navigation menu (Home, Report, History, Volunteer) |
| `strings.xml` | All user-facing text (localization-ready) |
| `colors.xml` | App color palette (pending: red, cleaned: green) |
| `styles.xml` | Material Design themes and text styles |

### ✅ Configuration Files (Complete)
| File | Purpose |
|------|---------|
| `build.gradle` | All dependencies (Room, Maps, Location, Glide, etc.) |
| `settings.gradle` | Project structure and repositories |
| `gradle.properties` | Gradle optimization settings |
| `proguard-rules.pro` | Code obfuscation rules for release builds |
| `AndroidManifest.xml` | App permissions, activities, FileProvider |
| `file_paths.xml` | FileProvider configuration for image sharing |

---

## Implementation Checklist

### Phase 1: Project Setup ✅
- [x] Create folder structure
- [x] Configure build.gradle with dependencies
- [x] Set up AndroidManifest.xml with permissions
- [x] Create application class (ParyaravaranApp.kt)

### Phase 2: Database ✅
- [x] Create Room entities (WasteReport, User)
- [x] Create DAOs with CRUD + queries
- [x] Create Database singleton
- [x] Create Repositories for business logic

### Phase 3: Core Features ✅
- [x] Location capture (LocationHelper)
- [x] Image compression (ImageCompressionHelper)
- [x] Photo picker (camera + gallery)
- [x] GPS auto-fill in report form
- [x] Eco-Karma point system
- [x] Report status management (PENDING ↔ CLEANED)

### Phase 4: User Interface ✅
- [x] Bottom navigation (4 tabs)
- [x] Home screen with map + Eco-Karma badge
- [x] New Report flow (3 taps)
- [x] Report History list
- [x] Volunteer Dashboard with pending reports

### Phase 5: Additional Features ✅
- [x] RecyclerView adapter for reports
- [x] Material Design styling
- [x] Color-coded pins (red/green)
- [x] Report details with photo thumbnail
- [x] Offline queue schema (isSyncPending flag)

### Phase 6: Polish & Testing ⏳
- [ ] Test on physical device/emulator
- [ ] Verify GPS capture accuracy
- [ ] Test image compression (< 500 KB)
- [ ] Validate map pin display (< 2 seconds)
- [ ] Test offline queue and sync
- [ ] Handle error cases gracefully

---

## Next Steps for Developer

### Immediate (Before First Run)
1. **Open Android Studio** and import the project
2. **Replace Google Maps API Key** in `AndroidManifest.xml`
3. **Build the project**: Build → Make Project
4. **Run on emulator/device**: Run → Run 'app'

### Testing Phase
1. **Grant permissions** when prompted (location, camera, storage)
2. **Test GPS capture**: Open NewReportFragment, verify coordinates populate
3. **Test photo upload**: Take/select photo, verify it displays
4. **Test report submission**: Submit report, verify Eco-Karma increments by +10
5. **Test map display**: Verify pins appear on home screen within 2 seconds
6. **Test "Mark as Cleaned"**: Volunteer tab, change status, verify color change

### Enhancement Opportunities
- **Google Maps Integration**: Add custom map styles, clustering for many pins
- **Advanced Filtering**: Filter reports by category, status, date range
- **User Authentication**: Firebase Auth for multi-user support
- **Backend Sync**: Implement Firebase Firestore for cloud persistence
- **Analytics Dashboard**: NGO/municipality view of all reports
- **Push Notifications**: Alert volunteers of new nearby reports
- **Search & Autocomplete**: Find locations and reports

### Code Quality
- Add unit tests for ViewModels and Repositories
- Add UI tests for fragments (Espresso)
- Implement error handling and logging
- Add input validation for edge cases
- Optimize database queries for large datasets

---

## Key Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| AndroidX | 1.6+ | Modern Android framework |
| Room | 2.5.2 | Local database persistence |
| Google Play Services Maps | 18.1.0 | Google Maps integration |
| Google Play Services Location | 21.0.1 | GPS/location services |
| CameraX | 1.2.3 | Modern camera API |
| Glide | 4.15.1 | Image loading & compression |
| Material Components | 1.9.0 | UI/UX design system |
| Lifecycle | 2.6.1 | ViewModel, LiveData, etc. |

---

## Permission Model

### Required Permissions
```xml
ACCESS_FINE_LOCATION      <!-- Precise GPS -->
CAMERA                    <!-- Photo capture -->
INTERNET                  <!-- Future backend sync -->
READ_EXTERNAL_STORAGE     <!-- Photo access -->
WRITE_EXTERNAL_STORAGE    <!-- Cache images -->
```

### Runtime Permissions (Android 6.0+)
- Location: Requested when opening NewReportFragment
- Camera: Requested when tapping "Capture Photo"
- Storage: Requested when accessing gallery

---

## Database Schema

### waste_reports Table
```
id (INT, PK)
userId (TEXT)
latitude (REAL)
longitude (REAL)
photoUri (TEXT)
category (TEXT)
status (TEXT) - "PENDING" or "CLEANED"
ecoKarmaPoints (INT)
timestamp (LONG)
isSyncPending (BOOLEAN)
```

### users Table
```
userId (TEXT, PK)
totalEcoKarmaPoints (INT)
reportCount (INT)
createdAt (LONG)
```

---

## Common Errors & Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `MapsInitializationException` | Invalid/missing API key | Add Google Maps API key to AndroidManifest.xml |
| `SecurityException: Location permission` | Missing FINE_LOCATION permission | Grant location permission in app settings |
| `com.google.android.gms.tasks.RuntimeExecutionException` | Google Play Services not installed | Install Google Play Services on emulator |
| `Crashes on report submission` | Insufficient disk space | Clear app cache, restart emulator |
| `Map doesn't show pins` | Markers not added to map | Verify HomeFragment.displayMarkers() implementation |
| `Image compression fails` | Invalid file path | Verify photoUri points to valid file |

---

## Support & Debug Tips

### Enable Verbose Logging
```kotlin
// In ParyaravaranApp.kt
if (BuildConfig.DEBUG) {
    Log.d("Paryavarane", "Debug mode enabled")
}
```

### Database Inspection
- Use Android Studio's Device File Explorer to inspect SQLite database
- Path: `/data/data/com.example.paryavarane/databases/paryavarane_database`

### Map Debugging
- Enable map debugging in HomeFragment.onMapReady()
- Add custom markers with tags for testing
- Use GoogleMap.setOnMarkerClickListener() for info window debugging

---

**Last Updated**: May 11, 2026  
**Developer**: Kareem Sab  
**Status**: ✅ Core Implementation Complete - Ready for Testing
