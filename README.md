# OneTap 📱

<div align="center">
  <img width="200" height="200" alt="OneTap Logo" src="https://github.com/user-attachments/assets/2b4413b2-f7a5-4fb9-ab24-287b7b22102f" />
  
  **Download without leaving the moment.**
  
  [![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://android.com)
  [![API](https://img.shields.io/badge/API-26%2B-brightgreen.svg?style=flat)](https://android-arsenal.com/api?level=26)
  [![Kotlin](https://img.shields.io/badge/Kotlin-100%25-blue.svg)](https://kotlinlang.org)
  [![License](https://img.shields.io/badge/License-Proprietary-red.svg)](LICENSE)
</div>

## 🎯 About

OneTap is a powerful Android application that allows you to save videos from popular social media platforms without ever leaving your feed. Simply copy a link, tap the floating bubble, and let OneTap handle the rest.

### Supported Platforms
- 🎵 **TikTok** - Download videos with original quality
- 📸 **Instagram** - Save posts, reels, and stories
- 📘 **Facebook** - Download videos and posts
- 🐦 **X (Twitter)** - Save videos and GIFs
- 🎬 **YouTube** - Download videos (client-side processing)

## ✨ Features

### 🚀 Core Features
- **One-Tap Download** - Copy link → Tap bubble → Done
- **Floating Bubble Interface** - Access OneTap from anywhere
- **Background Processing** - Downloads happen silently
- **Gallery Integration** - Videos save directly to your gallery
- **Multi-Platform Support** - Works with 5+ major platforms

### 🔧 Technical Features
- **Hybrid Processing** - Client-side YouTube processing, server-side for others
- **Optimized Downloads** - Smart retry logic and error handling
- **Battery Optimized** - Efficient background service
- **Modern UI** - Material Design 3 with Jetpack Compose
- **Adaptive Icon** - Fits perfectly with Android themes

## 📱 Screenshots

*Coming soon*

## 🚀 What's New in v1.3

### 🛠️ Bug Fixes
- **Fixed Bubble Stability** - Resolved critical crash issues on certain devices
- **Improved Service Reliability** - More robust background processing
- **Enhanced Error Handling** - Better user feedback for failed downloads

### 🎨 UI/UX Improvements
- **Brand New Icon** - Clean, adaptive round icon design
- **Optimized Interface** - Smoother animations and transitions
- **Better Notifications** - Improved download progress feedback

### ⚡ Performance
- **Faster Processing** - Optimized download engine
- **Battery Optimization** - Better power management
- **Samsung/Xiaomi Support** - Enhanced compatibility with custom Android skins

## 📥 Installation

### New Installation
1. **Download** the latest APK from [Releases](../../releases)
2. **Enable Unknown Sources** - Go to Settings > Security > Install unknown apps
3. **Install** the APK file
4. **Grant Permissions** - Allow overlay and storage permissions
5. **Enjoy!** - Start downloading videos with OneTap

### Updating Existing Installation
1. **Download** the latest version
2. **Open** the APK file
3. **Tap Update** - Your settings and data will be preserved

## 🛠️ Technical Stack

### Frontend (Android App)
- **Language**: Kotlin 100%
- **UI Framework**: Jetpack Compose
- **Architecture**: MVVM with Repository Pattern
- **Networking**: Retrofit + OkHttp
- **Async**: Kotlin Coroutines
- **DI**: Manual Dependency Injection



## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   UI Layer      │    │  Repository      │    │  Network Layer  │
│                 │    │                  │    │                 │
│ • MainActivity  │◄──►│ • VideoRepository│◄──►│ • ApiClient     │
│ • BubbleService │    │ • Error Handling │    │ • YoutubeClient │
│ • Compose UI    │    │ • Retry Logic    │    │ • Retrofit APIs │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## ▶️ How It Works

1. **Find & Copy** - Copy the link of any video you want to save (TikTok, Instagram, etc.)
2. **Tap the Bubble** - Tap the floating OneTap icon on your screen
3. **Done** - The video saves silently to your gallery while you keep scrolling

## 🔧 Development Setup

### Prerequisites
- Android Studio Arctic Fox or newer
- JDK 11+
- Android SDK API 26+
- Git

### Building from Source
```bash
# Clone the repository
git clone https://github.com/easway/OneTap-Releases.git
cd OneTap

# Open in Android Studio
# OR build from command line
./gradlew assembleDebug
```

### Project Structure
```
OneTap/
├── app/
│   ├── src/main/java/com/example/onetap/
│   │   ├── network/          # API clients and networking
│   │   ├── repository/       # Data layer
│   │   ├── ui/              # Compose UI components
│   │   ├── utils/           # Utility classes
│   │   └── MainActivity.kt   # Main entry point
│   └── src/main/res/        # Resources
├── OneTap-Server/           # Python backend (separate repo)
└── README.md
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Workflow
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📋 Roadmap

### Upcoming Features
- [ ] **Batch Downloads** - Download multiple videos at once
- [ ] **Download Queue** - Manage and prioritize downloads
- [ ] **Custom Quality Selection** - Choose video resolution
- [ ] **Dark/Light Theme Toggle** - User preference themes
- [ ] **Download History** - Track downloaded content
- [ ] **More Platforms** - Reddit, Pinterest, LinkedIn support

### Technical Improvements
- [ ] **Full NewPipe Integration** - Complete client-side YouTube processing
- [ ] **Offline Mode** - Cache and retry failed downloads
- [ ] **Advanced Settings** - Customize download behavior
- [ ] **Analytics Dashboard** - Usage statistics and insights

## 🐛 Known Issues

- **NewPipe Integration**: Currently in development - YouTube processing temporarily uses server fallback
- **Android 14 Compatibility**: Some overlay permissions may require manual setup
- **Custom ROMs**: May require additional battery optimization settings

## 📊 Performance

- **Download Speed**: Optimized for fast processing
- **Battery Usage**: Minimal background impact
- **Memory Footprint**: Lightweight design
- **Compatibility**: Android 8.0+ (API 26+)

## 🔒 Privacy & Security

- **No Data Collection** - OneTap doesn't collect personal information
- **Local Processing** - Videos are processed and stored locally
- **Secure Downloads** - All connections use HTTPS
- **Open Source** - Transparent development process

## 📄 License

```
Copyright © 2025 EasWay. All rights reserved.

This software is proprietary and confidential. Unauthorized copying, distribution, 
or modification of this software is strictly prohibited.
```

## 📞 Support

- **Issues**: [GitHub Issues](../../issues)
- **Email**: godfredfokuo199@gmail.com
- **Website**: [Portfolio](https://godfred-fokuo.vercel.app/)

## 🙏 Acknowledgments

- **NewPipe Team** - For the excellent YouTube extraction library
- **Material Design** - For the beautiful design system
- **Android Community** - For continuous inspiration and support

---

<div align="center">
  Made by EasWay
  
  **Download and leave a comment.**
</div>
