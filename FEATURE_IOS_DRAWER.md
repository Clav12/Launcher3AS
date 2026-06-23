# iOS-Style App Drawer Feature

## Overview
This feature adds support for an iOS-style app drawer to Launcher3AS, allowing users to disable the traditional app drawer and have all apps integrated into the workspace, similar to iOS.

## What's New

### 1. **App Drawer Style Manager** (`AppDrawerStyle.java`)
- Centralized management of different app drawer styles
- Supports 5 drawer styles:
  - **Normal**: Traditional app drawer
  - **iOS**: No app drawer (iOS-style)
  - **Horizontal List**: Horizontal scrolling list
  - **Vertical Paged**: Vertically paged drawer
  - **Fullscreen**: Fullscreen app drawer

### 2. **Preference Integration** (`LauncherPrefs.kt`)
- New preferences added:
  - `APP_DRAWER_STYLE`: Current drawer style setting
  - `APP_DRAWER_STYLE_IOS_MIGRATED`: Flag for iOS migration
  - `DRAWER_SCROLLBAR`: Toggle scrollbar visibility
  - Additional landscape/rotation preferences

### 3. **UI Resources**
- **strings_ios_drawer.xml**: Localized strings for iOS drawer feature
- **launcher_app_drawer_preferences.xml**: Preferences UI layout
- **arrays_drawer_styles.xml**: Array values for drawer style options

### 4. **Touch Controller Updates**
- **AllAppsSwipeController.java**: Handles swipe gestures
  - Disables swipe if iOS-style drawer is active
  - Prevents accidental all-apps access when iOS mode enabled

## How to Use

### Enable iOS-Style Drawer
1. Open Launcher Settings
2. Navigate to App Drawer preferences
3. Select "iOS Style (No Drawer)"
4. All apps will be integrated into the home screen workspace

### Change Back to Normal
1. Open Launcher Settings
2. Navigate to App Drawer preferences
3. Select any drawer style other than "iOS Style"
4. App drawer will be restored

## Implementation Details

### Key Classes
- **AppDrawerStyle**: Style configuration and validation
- **LauncherPrefs**: Preference management
- **AllAppsSwipeController**: Touch gesture handling

### Preference Flow
```
User Preference → LauncherPrefs → AppDrawerStyle.get() → Style-specific behavior
```

### iOS Migration
When switching to iOS style:
1. All apps from the app drawer are migrated to the workspace
2. Migration flag (`APP_DRAWER_STYLE_IOS_MIGRATED`) prevents duplicate migrations
3. Apps are queued through `ItemInstallQueue` for proper installation

## Configuration

### Preferences UI
```xml
<ListPreference
    android:key="pref_app_drawer_style"
    android:entries="@array/pref_app_drawer_style_entries"
    android:entryValues="@array/pref_app_drawer_style_values"
    android:defaultValue="normal" />
```

### Default Values
- App Drawer Style: `normal`
- Drawer Scrollbar: `true` (visible)
- iOS Migration Flag: `false`

## Testing

### Test Cases
1. Switch between different drawer styles
2. Verify apps are accessible in workspace when iOS mode is active
3. Test app installation and updates with iOS mode enabled
4. Verify touch gestures are properly disabled when iOS mode is active
5. Test preference migration when updating

### Commands
```bash
# Build with iOS drawer feature
./gradlew :assembleDebug

# Install APK
adb install -r build/outputs/apk/debug/Launcher3-debug.apk

# Test iOS drawer
adb shell am start -W -n com.android.launcher3/.Launcher
```

## Future Enhancements

- Customize app organization in iOS mode
- App drawer animations for iOS mode
- Nested folder support for iOS layout
- Custom app grid sizes
- App drawer search in iOS mode

## References

- Based on Lunaris AOSP Launcher3 implementation
- iOS drawer implementation: https://github.com/Lunaris-AOSP/packages_apps_Launcher3

## Support

For issues or questions regarding the iOS-style app drawer, please refer to:
- Launcher3AS Issues: https://github.com/Clav12/Launcher3AS/issues
- Feature Documentation: This file
