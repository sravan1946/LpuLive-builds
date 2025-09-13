# LpuLive Unofficial Chat Application

A modern, unofficial chat app for LPU students, built with Flutter. Enjoy real-time messaging, group chats, media sharing, and a familiar experience.

## Features

- **Group & Direct Messaging:** Chat in public course groups or privately with individuals.
- **Unread Message Indicators:** See unread counters on chat lists and an in-chat divider for new messages.
- **Media Sharing:** Send images, files, and view/download media directly in chat.
- **Reply to Messages:** Quote and reply to specific messages, with context shown in the chat bubble.
- **User Profiles:** Display sender names and profile images for every message.
- **Modern UI:** Clean, responsive design with avatars, timestamps, and message bubbles.
- **Group Management:** Create new groups, view group info, and manage group members.
- **Authentication:** Secure login and token storage for user sessions.
- **Persistent State:** Unread counts and last-read positions are saved per group.
- **WebSocket Real-Time Updates:** Instant message delivery and status updates.

## Getting Started

### Prerequisites

- [Flutter SDK](https://flutter.dev/docs/get-started/install)
- Dart (comes with Flutter)
- Android/iOS device or emulator

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/LpuLive-unofficial.git
   cd LpuLive-unofficial
   ```

2. **Install dependencies:**
   ```bash
   flutter pub get
   ```

3. **Run the app:**
   ```bash
   flutter run
   ```

### Configuration

- Update backend URLs and API keys in the relevant files if needed (see `lib/models/chat_message_model.dart` for media URL handling).
- Make sure your device/emulator has internet access.
- The app uses WebSocket for real-time chat; ensure your backend is reachable.

## Project Structure

- `lib/models/` — Data models (chat messages, users, groups, etc.)
- `lib/pages/` — Main screens (chat, groups, profile, direct messages, etc.)
- `lib/widgets/` — Reusable UI components (message bubbles, avatars, reply previews, etc.)
- `lib/services/` — API, WebSocket, and utility services for chat, authentication, and state.
- `lib/utils/` — Utility functions and helpers.
- `assets/` — App icons and images.

## Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss your ideas.

## License

This project is unofficial and not affiliated with LPU. See [LICENSE](LICENSE) for details.