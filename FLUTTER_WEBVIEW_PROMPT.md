# Cursor AI Prompt — Flutter WebView Fullscreen App

> **Copy-paste this entire prompt into Cursor AI to generate the Flutter project.**

---

## Goal

Build a Flutter app that loads a hosted React web app inside a fullscreen edge-to-edge WebView. The web app already handles all safe area insets via CSS `env(safe-area-inset-*)`. Flutter must **not** add any safe area padding — it only provides a transparent, fullscreen WebView container.

---

## Requirements

### 1. Fullscreen Edge-to-Edge

- The app must render content **behind** the system status bar and navigation bar (both Android and iOS).
- There must be **no white bars**, no Flutter `SafeArea` widget, and no manual padding/margin around the WebView.

### 2. System UI Configuration

- **Status bar**: Transparent background, light icons (use `SystemUiOverlayStyle`).
- **Android navigation bar**: Transparent background, edge-to-edge enabled.
- Use `SystemChrome.setEnabledSystemUIMode(SystemUiMode.edgeToEdge)` to enable edge-to-edge.
- Set `SystemChrome.setSystemUIOverlayStyle` with transparent status bar and navigation bar.

### 3. WebView Setup

- Use the [`webview_flutter`](https://pub.dev/packages/webview_flutter) package (latest stable, v4+).
- The WebView must:
  - Load the URL: `https://YOUR_DEPLOYED_URL_HERE` (replace with actual deployed URL).
  - Fill the **entire screen** — no padding, no margin, no `SafeArea`.
  - Enable JavaScript.
  - Allow inline media playback (for iOS).
  - Support `viewport-fit=cover` (the web app already sets this).
- On Android, also add `webview_flutter_android` for platform-specific config if needed.

### 4. Safe Area Handling

- **CRITICAL**: Safe area is handled **entirely by the web app** using CSS:
  ```css
  :root {
    --safe-top: env(safe-area-inset-top, 0px);
    --safe-bottom: env(safe-area-inset-bottom, 0px);
    --safe-left: env(safe-area-inset-left, 0px);
    --safe-right: env(safe-area-inset-right, 0px);
  }
  ```
- Flutter must **NOT** wrap the WebView in `SafeArea`.
- Flutter must **NOT** add any padding or margin.
- The WebView's viewport meta tag is: `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">`.

### 5. Prevent Common Issues

| Issue | Prevention |
|---|---|
| White bar at top | Status bar must be transparent; no `SafeArea` |
| White bar at bottom | Nav bar must be transparent; no `SafeArea`; edge-to-edge mode |
| Double padding | Flutter adds ZERO padding; web handles all insets |
| Layout shift on load | Set scaffold background to match web app bg (`#F5F2EF` / `hsl(30, 12%, 96%)`) |
| Bounce/overscroll | Disable overscroll on Android if desired |

---

## Complete Flutter Code

### `pubspec.yaml` dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  webview_flutter: ^4.10.0
  webview_flutter_android: ^4.3.0
  webview_flutter_wkwebview: ^3.16.0
```

### `lib/main.dart`

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:webview_flutter/webview_flutter.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();

  SystemChrome.setEnabledSystemUIMode(SystemUiMode.edgeToEdge);

  SystemChrome.setSystemUIOverlayStyle(const SystemUiOverlayStyle(
    statusBarColor: Colors.transparent,
    statusBarIconBrightness: Brightness.dark,
    statusBarBrightness: Brightness.light,
    systemNavigationBarColor: Colors.transparent,
    systemNavigationBarIconBrightness: Brightness.dark,
    systemNavigationBarContrastEnforced: false,
  ));

  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Salon App',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        scaffoldBackgroundColor: const Color(0xFFF5F2EF),
      ),
      home: const WebViewScreen(),
    );
  }
}

class WebViewScreen extends StatefulWidget {
  const WebViewScreen({super.key});

  @override
  State<WebViewScreen> createState() => _WebViewScreenState();
}

class _WebViewScreenState extends State<WebViewScreen> {
  late final WebViewController _controller;

  @override
  void initState() {
    super.initState();

    _controller = WebViewController()
      ..setJavaScriptMode(JavaScriptMode.unrestricted)
      ..setBackgroundColor(const Color(0xFFF5F2EF))
      ..setNavigationDelegate(
        NavigationDelegate(
          onPageStarted: (url) => debugPrint('Loading: $url'),
          onPageFinished: (url) {
            debugPrint('Loaded: $url');
            _injectSafeAreaInsets();
          },
          onWebResourceError: (error) =>
              debugPrint('WebView error: ${error.description}'),
        ),
      )
      ..loadRequest(Uri.parse('https://YOUR_DEPLOYED_URL_HERE'));
  }

  /// Reads real device padding (status bar, gesture bar, notch)
  /// and injects them as CSS custom properties into the web app.
  void _injectSafeAreaInsets() {
    final padding = MediaQuery.of(context).padding;
    final dpr = MediaQuery.of(context).devicePixelRatio;

    // padding values are already in logical pixels — use directly
    final top = padding.top;
    final bottom = padding.bottom;
    final left = padding.left;
    final right = padding.right;

    final js = '''
      (function() {
        var root = document.documentElement.style;
        root.setProperty('--flutter-safe-top', '${top}px');
        root.setProperty('--flutter-safe-bottom', '${bottom}px');
        root.setProperty('--flutter-safe-left', '${left}px');
        root.setProperty('--flutter-safe-right', '${right}px');
      })();
    ''';

    _controller.runJavaScript(js);
    debugPrint('Injected safe area: top=$top bottom=$bottom left=$left right=$right');
  }

  @override
  Widget build(BuildContext context) {
    // NO SafeArea. NO padding. Full screen WebView.
    return Scaffold(
      body: WebViewWidget(controller: _controller),
    );
  }
}
```

### `android/app/src/main/res/values/styles.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="LaunchTheme" parent="@android:style/Theme.Light.NoTitleBar">
        <item name="android:windowBackground">@drawable/launch_background</item>
        <item name="android:windowLayoutInDisplayCutoutMode">shortEdges</item>
        <item name="android:windowTranslucentStatus">true</item>
        <item name="android:windowTranslucentNavigation">true</item>
    </style>
    <style name="NormalTheme" parent="@android:style/Theme.Light.NoTitleBar">
        <item name="android:windowBackground">@android:color/transparent</item>
        <item name="android:windowLayoutInDisplayCutoutMode">shortEdges</item>
    </style>
</resources>
```

### `android/app/src/main/res/values-v31/styles.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="NormalTheme" parent="@android:style/Theme.Light.NoTitleBar">
        <item name="android:windowBackground">@android:color/transparent</item>
        <item name="android:windowLayoutInDisplayCutoutMode">always</item>
    </style>
</resources>
```

### iOS Configuration

In `ios/Runner/Info.plist`, ensure:

```xml
<key>UIViewControllerBasedStatusBarAppearance</key>
<false/>
```

This allows `SystemChrome.setSystemUIOverlayStyle` to control status bar appearance.

---

## Testing Instructions

### Android Testing

1. **Gesture navigation** (Android 10+):
   - Verify content renders behind the transparent navigation bar.
   - Verify bottom nav in web app has proper bottom padding (no overlap with gesture indicator).
   - Swipe from edges — gestures should work normally.

2. **3-button navigation**:
   - Verify no white bar appears above the navigation buttons.
   - Verify web app bottom nav still has correct spacing.

3. **Notch/punch-hole devices**:
   - Verify header content doesn't overlap the camera cutout.
   - Rotate to landscape — verify left/right safe areas work.

### iOS Testing

1. **Notch devices** (iPhone X+):
   - Verify header respects the notch (status bar area).
   - Verify bottom nav respects the home indicator area.
   - No double padding anywhere.

2. **Non-notch devices** (iPhone SE):
   - Verify safe area falls back to 0 and layout looks correct.
   - Status bar area should still be respected.

3. **Landscape mode**:
   - Verify left/right safe areas are applied.
   - Content should not be hidden behind the notch.

### Common Checks (Both Platforms)

- [ ] No white bars at top or bottom
- [ ] No content hidden behind status bar
- [ ] No content hidden behind navigation bar / home indicator
- [ ] No double padding (Flutter + CSS)
- [ ] Scrolling works smoothly
- [ ] Bottom navigation in web app is fully tappable
- [ ] Header buttons are fully tappable
- [ ] No layout shift when page loads

---

## Architecture Summary

```
┌─────────────────────────────┐
│     Flutter App (Host)      │
│  ┌───────────────────────┐  │
│  │   Scaffold (no safe   │  │
│  │    area, no padding)  │  │
│  │  ┌─────────────────┐  │  │
│  │  │   WebViewWidget  │  │  │
│  │  │  (full screen)   │  │  │
│  │  │                  │  │  │
│  │  │  ┌────────────┐  │  │  │
│  │  │  │ React App  │  │  │  │
│  │  │  │ CSS env()  │  │  │  │
│  │  │  │ handles    │  │  │  │
│  │  │  │ all safe   │  │  │  │
│  │  │  │ areas      │  │  │  │
│  │  │  └────────────┘  │  │  │
│  │  └─────────────────┘  │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

**Key principle**: Flutter = fullscreen transparent container. Web app = all layout & safe area logic.
