# AIDE Clone

Android IDE for on-device Android development. Built with Java, Material Design 3,
and a real APK build pipeline.

## Features

### Project Management
- **New Project**: scaffold a complete Android Studio-compatible project from a template
- **Open Project**: open any existing Android project folder via SAF
- **Recent Projects**: track and reopen recently used projects
- **Templates**: 8 starter templates (Empty, Basic, Fullscreen, Navigation Drawer,
  Bottom Navigation, Login, Material App, Jetpack Compose)

### Code Editor
- Custom `CodeEditorView` (no third-party editor dependency)
- Syntax highlighting for Java, Kotlin, XML, Gradle, JSON, HTML, CSS, JS,
  Properties, and Markdown
- Line numbers with current-line highlight
- Auto-indent (smart `{` handling)
- Undo / redo (per-tab stack)
- Search & replace (single + replace-all)
- Multi-tab editing
- Auto-save (configurable interval, runs while editor is visible)

### XML Designer
- Edit XML source in editor pane
- Live preview (inflates XML into a container)
- Refresh button to re-render after manual edits
- Reports XML parse errors inline

### File Manager
- Recursive directory navigation
- New file / new folder
- Rename, delete
- Copy / cut / paste
- Move (cut + paste in another folder)

### Build System
- Real on-device APK pipeline:
  1. `aapt2 compile` + `aapt2 link` (resources)
  2. `javac` (Java sources against `android.jar`)
  3. `d8` (`.class` → `classes.dex`)
  4. APK packaging (merge dex into base.apk)
  5. `zipalign` (4-byte alignment)
  6. `apksigner` (sign with debug or release keystore)
- Real-time build log with step labels
- Output: `app-debug.apk` or `app-release.apk`
- One-tap install (launches package installer)

### Logcat
- Real-time system logcat reader (via `logcat` process)
- Filter by level (V/D/I/W/E/F)
- Filter by tag (substring)
- Filter by text (substring)
- Pause / resume live capture
- Clear log buffer

### Terminal
- Built-in command interpreter
- Commands: `ls`, `cd`, `pwd`, `cat`, `echo`, `mkdir`, `rmdir`, `rm`, `mv`, `cp`,
  `touch`, `clear`, `help`, `exit`, `date`, `whoami`
- Path resolution: `.`, `..`, `~`, absolute, relative

### Settings
- **Appearance**: Light / Dark / Follow System
- **Editor**: Font size, tab size, word wrap, auto save, auto save interval,
  line numbers, current-line highlight, bracket matching, auto indent
- **Build**: Debug / Release, verbose output, keep intermediate files

### UI
- Material Design 3 with dynamic light/dark themes
- Navigation drawer for project actions
- Bottom navigation for in-project panels (Files, Editor, Build, Logcat)
- Smooth Material transitions and elevation

## Project Structure

```
AIDEClone/
├── app/
│   ├── build.gradle
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/aideclone/
│       │   ├── App.java
│       │   ├── activities/
│       │   │   ├── MainActivity.java
│       │   │   ├── NewProjectActivity.java
│       │   │   ├── EditorActivity.java
│       │   │   ├── TemplateActivity.java
│       │   │   ├── TerminalActivity.java
│       │   │   ├── LogcatActivity.java
│       │   │   ├── SettingsActivity.java
│       │   │   └── BuildToolsActivity.java
│       │   ├── fragments/
│       │   │   ├── HomeFragment.java
│       │   │   ├── RecentProjectsFragment.java
│       │   │   ├── FilesFragment.java
│       │   │   ├── EditorFragment.java
│       │   │   ├── DesignerFragment.java
│       │   │   ├── BuildFragment.java
│       │   │   ├── LogcatFragment.java
│       │   │   └── SettingsFragment.java
│       │   ├── adapters/
│       │   │   ├── FileListAdapter.java
│       │   │   ├── TemplateAdapter.java
│       │   │   ├── RecentProjectAdapter.java
│       │   │   └── LogcatAdapter.java
│       │   ├── models/
│       │   │   ├── Project.java
│       │   │   ├── ProjectTemplate.java
│       │   │   ├── FileItem.java
│       │   │   ├── EditorTab.java
│       │   │   └── LogEntry.java
│       │   ├── utils/
│       │   │   ├── FileUtil.java
│       │   │   ├── SettingsManager.java
│       │   │   ├── ThemeManager.java
│       │   │   ├── ProjectManager.java
│       │   │   ├── TemplateGenerator.java
│       │   │   ├── SyntaxHighlighter.java
│       │   │   ├── BuildManager.java
│       │   │   └── LogcatReader.java
│       │   ├── views/
│       │   │   └── CodeEditorView.java
│       │   └── services/
│       │       └── AutoSaveService.java
│       ├── res/
│       │   ├── drawable/        (75 vector icons)
│       │   ├── layout/          (18 layouts)
│       │   ├── menu/            (4 menus)
│       │   ├── values/
│       │   ├── values-night/
│       │   ├── xml/             (preferences, backup rules)
│       │   └── mipmap-anydpi-v26/
│       └── assets/
├── gradle/wrapper/gradle-wrapper.properties
├── build.gradle
├── settings.gradle
├── gradle.properties
└── .gitignore
```

## Building the IDE Itself

### Requirements
- Android Studio Hedgehog (2023.1) or newer
- JDK 17
- Android SDK with platform 34 and build-tools 34

### Steps
1. Open the `AIDEClone` folder in Android Studio.
2. Wait for Gradle sync to complete.
3. If Android Studio reports a missing `gradle-wrapper.jar`, run from the
   project root:
   ```
   gradle wrapper
   ```
   (Or accept Android Studio's offer to generate it.)
4. Click Run (Shift+F10) to build and install the IDE on a device or emulator.

### Permissions
The IDE requests storage permission so it can read/write project files.
On Android 11+ you may need to grant "All files access" in system settings
for the IDE to access shared storage. Projects created inside the app's
own external storage (`/Android/data/com.aideclone/files/projects/`) do
not require any extra permission.

## Setting Up the On-Device Build Toolchain

To build APKs from within the IDE you need to provide the standard Android
build tools once. After that, every "Build APK" tap runs the full pipeline
on-device.

### Tools you need
| Tool | Where to find it |
|------|------------------|
| `aapt2` | `android-sdk/build-tools/<version>/aapt2` |
| `d8` | `android-sdk/build-tools/<version>/d8` |
| `zipalign` | `android-sdk/build-tools/<version>/zipalign` |
| `apksigner` | `android-sdk/build-tools/<version>/apksigner` |
| `android.jar` | `android-sdk/platforms/android-34/android.jar` |
| `debug.keystore` | `~/.android/debug.keystore` (or generate one) |

### How to get them onto your device
1. Copy all six files into a single folder on your device, e.g.:
   `/storage/emulated/0/AideTools/`
2. In the IDE, open **Build Tools Setup** (drawer menu → Build Tools Setup).
3. For each field, either:
   - Tap **`...`** to pick the file via the system file picker, or
   - Type the absolute path manually.
4. Tap **Test** to verify each path exists.
5. Tap **Save**.

### Default keystore password
If you use the standard Android debug keystore:
- Keystore password: `android`
- Key alias: `androiddebugkey`
- Key password: `android`

### Generating a fresh debug keystore
On a computer with a JDK installed:
```
keytool -genkey -v -keystore debug.keystore \
  -storepass android -alias androiddebugkey -keypass android \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -dname "CN=Android Debug,O=Android,C=US"
```
Copy the resulting `debug.keystore` to your device and pick it in Build Tools Setup.

## Building an APK from a Project

1. Create or open a project inside the IDE.
2. Tap the **Build** tab in the bottom navigation.
3. Tap **Build APK**.
4. Watch the build log stream in real-time.
5. On success, the APK path is displayed. Tap **Install** to launch the
   system package installer.

The built APK is placed at:
```
<project>/build/outputs/apk/<debug|release>/app-<debug|release>.apk
```

## Tech Stack

- **Language**: Java 17
- **Min SDK**: 26 (Android 8.0)
- **Target SDK**: 34 (Android 14)
- **UI**: Material Design 3 (`com.google.android.material:material:1.11.0`)
- **Architecture**: Single activity + fragments, with adapters, models,
  utils, services, and custom views clearly separated
- **No third-party editor libraries**: the code editor is a custom
  `AppCompatEditText` subclass with a custom `SyntaxHighlighter`

## License

This project is provided as-is for educational and personal use.
