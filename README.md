# HealthHub - AI-Powered Healthcare App

A comprehensive Android healthcare application with AI-powered exercise and meditation assistant,
built using the RunAnywhere SDK for on-device AI inference.

## What This App Does

HealthHub is your complete healthcare companion featuring:

1. **HealthHub Home** - Your healthcare dashboard with quick actions
2. **AI Exercise & Meditation Assistant** - Specialized on-device AI for exercise and meditation
   guidance (floating chat button)
3. **Appointment Booking** - Schedule healthcare visits
4. **Services Directory** - Browse available healthcare services
5. **Help & Support** - Access FAQs and contact information

## Key Features

- **🏥 HealthHub Branding**: Professional healthcare app with consistent branding across all screens
- **💬 Exercise & Meditation AI Chat**: Specialized AI assistant focused on exercise routines and
  meditation techniques (bottom right button)
- **📅 Appointment Booking**: Schedule healthcare visits with ease
- **🏥 Services Directory**: Browse comprehensive healthcare services
- **❓ Help & Support**: Emergency info, contact details, and FAQs
- **🤖 On-Device AI**: All AI inference runs locally on your device - no data leaves your phone
- **⚡ Real-time Streaming**: See AI responses generate word-by-word
- **📱 Modern UI**: Beautiful Material Design 3 interface

## App Screens

### 🏠 Home

- Welcome to HealthHub dashboard
- Quick action cards for all features
- Health tip of the day
- Easy navigation to all sections

### 💬 Exercise & Meditation AI Assistant (Floating Popup)

**What It Covers:**

- ✅ **Exercise**: Workout routines, fitness techniques, proper form, training tips
- ✅ **Meditation**: Mindfulness practices, breathing exercises, relaxation techniques
- ❌ **NOT covered**: Medical diagnoses, medications, nutrition (redirects to healthcare
  professional)

**How to Access:**

- Tap the blue chat button in the bottom right corner (available on all screens)
- Ask questions about exercise or meditation
- Get personalized guidance and tips
- Download and manage AI models
- Real-time streaming responses

**Example Questions:**

- "What's a good beginner workout routine?"
- "How do I meditate for better sleep?"
- "What are some breathing exercises for stress?"
- "How can I improve my running form?"

### 📅 Appointment

- Patient information form
- Date and time selection
- Reason for visit
- Office hours display
- Book appointment button

### 🏥 Services
- Primary Care
- Urgent Care
- Telemedicine
- Laboratory Services
- Vaccination Services
- Health Screenings

### ❓ Help & Support

- 🚨 Emergency information
- 📞 Contact details (Phone, Email, Fax)
- 📍 Location information
- ❓ Comprehensive FAQs
- 📝 Send feedback button

## Navigation

### Bottom Navigation Bar (4 tabs):

- 🏠 **Home** - Main dashboard
- 📅 **Appointment** - Book visits
- 🏥 **Services** - Browse services
- ❓ **Help** - Support & FAQs

### Floating Chat Button:

- 💬 Blue circular button (bottom right, above nav bar)
- Always accessible from any screen
- Opens Exercise & Meditation AI Assistant popup

## Quick Start

### 1. Sync Dependencies

Open the project in Android Studio and sync Gradle dependencies:
- Click "Sync Now" when prompted
- Or go to **File > Sync Project with Gradle Files**

### 2. Build and Run

```bash
./gradlew assembleDebug
# Or open in Android Studio and click Run
```

### 3. Using the AI Exercise & Meditation Assistant

1. **Launch the app** - You'll see the HealthHub home screen
2. **Find the chat button** - Look for the blue floating button in the bottom right corner (above
   the navigation bar)
3. **Open AI Chat** - Tap the chat button to open the Exercise & Meditation Assistant popup
4. **Download a Model** (First time only):
    - Tap "Models" in the chat popup
    - Choose "SmolLM2 360M Q8_0" (119 MB - recommended for testing)
    - Tap "Download" and wait
5. **Load the Model**:
    - Once downloaded, tap "Load"
    - Wait for "Model loaded! Ready to chat."
6. **Start Asking**:
    - Type your exercise or meditation question
    - Examples: "morning yoga routine", "meditation for anxiety", "HIIT workout plan"
    - Tap "Send"
    - Watch the AI response stream in real-time

**Important**: The AI assistant is specialized in exercise and meditation only. For other medical
concerns, it will redirect you to book an appointment or consult a healthcare professional.

### 4. Explore Other Features

Use the bottom navigation bar to access:

- **Home**: Main dashboard with quick actions and health tips
- **Appointment**: Schedule a visit
- **Services**: Browse healthcare offerings
- **Help**: Get support and information

The **AI Chat button** is always accessible from any screen!

## Available AI Models

The app comes pre-configured with two models:

| Model | Size | Quality | Best For |
|-------|------|---------|----------|
| SmolLM2 360M Q8_0 | 119 MB | Basic | Testing, quick responses |
| Qwen 2.5 0.5B Instruct Q6_K | 374 MB | Better | General conversations |

## Technical Details

### SDK Components Used

- **RunAnywhere Core SDK**: Component architecture and model management
- **LlamaCpp Module**: Optimized llama.cpp inference engine with 7 ARM64 variants
- **Kotlin Coroutines**: For async operations and streaming

### Architecture

```
MyApplication (initialization)
    ↓
ChatViewModel (state management)
    ↓
ChatScreen (UI layer)
```

### Key Files

- `MyApplication.kt` - SDK initialization and model registration
- `ChatViewModel.kt` - Business logic and state management
- `MainActivity.kt` - UI components and composables

## Requirements

- Android 7.0 (API 24) or higher
- ~200 MB free storage (for smallest model)
- Internet connection (for downloading models)

## Troubleshooting

### Models not showing up

- Wait a few seconds for SDK initialization
- Tap "Refresh" in the Models section
- Check logcat for initialization errors

### Download fails

- Check internet connection
- Ensure sufficient storage space
- Verify INTERNET permission in AndroidManifest.xml

### App crashes during generation

- Try the smaller model (SmolLM2 360M)
- Close other apps to free memory
- Check that `largeHeap="true"` is set in AndroidManifest.xml

### Generation is slow

- This is normal for on-device inference
- Smaller models run faster
- Performance depends on device CPU

## Next Steps

Want to customize this app? Try:

1. **Add more models** - Edit `MyApplication.kt` → `registerModels()`
2. **Customize UI** - Edit `MainActivity.kt` compose functions~~~~
3. **Add system prompts** - Modify message format in `ChatViewModel.kt`
4. **Persist chat history** - Add Room database or DataStore
5. **Add model parameters** - Explore temperature, top-k, top-p settings

## Resources

- [Full Quick Start Guide](app/src/main/java/com/runanywhere/startup_hackathon20/QUICK_START_ANDROID.md)
- [RunAnywhere SDK Repository](https://github.com/RunanywhereAI/runanywhere-sdks)
- [SDK Documentation](https://github.com/RunanywhereAI/runanywhere-sdks/blob/main/CLAUDE.md)

## License

This example app follows the license of the RunAnywhere SDK.
