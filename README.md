# Productivity Dashboard

A Chrome extension to help you stay focused and productive by tracking website usage, blocking distracting sites, and providing a Pomodoro timer.

## Features

### 🚫 Site Blocker
- Block distracting websites to maintain focus
- Toggle blocker on/off with a simple switch
- Add or remove sites from your blocklist
- Beautiful blocked page UI with motivational messages
- Uses Chrome's declarativeNetRequest API for efficient blocking

### 📊 Usage Tracker
- Automatically track time spent on each website
- View usage statistics in real-time
- See how much time you've spent on each domain (in minutes)
- Data persists across browser sessions

### ⏱️ Pomodoro Timer
- Customizable focus timer (default: 25 minutes)
- Quick preset buttons (5m, 15m, 30m, 45m)
- Real-time countdown display
- Browser notifications when timer completes
- Timer persists even when popup is closed

## Installation

### From Source

1. Clone or download this repository
2. Open Chrome and navigate to `chrome://extensions/`
3. Enable "Developer mode" (toggle in the top right)
4. Click "Load unpacked"
5. Select the `productivity-chrome-extension` folder
6. The extension icon should now appear in your Chrome toolbar

## Usage

### Accessing the Dashboard
Click the Productivity Dashboard icon in your Chrome toolbar to open the popup interface.

### Blocking Websites
1. Enter a domain name (e.g., `instagram.com`) in the "Block Sites" input field
2. Click "Block" or press Enter
3. The site will be immediately blocked
4. Toggle the switch to enable/disable blocking without removing sites from your list
5. Click "Unblock" next to any site to remove it from your blocklist

### Using the Pomodoro Timer
1. Enter the number of minutes in the input field (or use quick preset buttons)
2. Click "Start" to begin the timer
3. The timer will count down and show remaining time
4. You'll receive a notification when the timer completes
5. Click "Stop" to cancel the timer at any time

### Viewing Usage Stats
Usage statistics are automatically displayed in the "Usage Stats" section, showing time spent on each website in minutes.

## Technical Details

### Architecture
- **Manifest Version**: 3
- **Background Service Worker**: Handles site blocking, usage tracking, and Pomodoro timer logic
- **Content Script**: Renders blocked page UI when accessing blocked sites
- **Popup UI**: Main interface for managing all features

### Permissions
- `storage`: Save user preferences and usage data
- `notifications`: Show Pomodoro completion alerts
- `alarms`: Manage Pomodoro timer
- `activeTab`, `tabs`: Track active tab for usage monitoring
- `scripting`: Inject content scripts
- `declarativeNetRequest`: Block websites efficiently
- `declarativeNetRequestWithHostAccess`: Required for blocking all URLs

### Data Storage
All data is stored locally using Chrome's `chrome.storage.local` API:
- Site usage statistics
- Blocked sites list
- Blocker enabled/disabled state
- Pomodoro timer state

## File Structure

```
productivity-chrome-extension/
├── manifest.json          # Extension configuration
├── background.js          # Service worker with core functionality
├── content.js            # Content script for blocked page UI
├── app.js                # (Unrelated file)
├── assets/
│   └── icon128.png       # Extension icon
└── popup/
    ├── popup.html        # Popup UI structure
    ├── popup.js          # Popup UI logic
    └── popup.css         # Popup styling
```

## Development

### Key Classes

- **StorageService**: Utility class for saving/loading data from Chrome storage
- **SiteBlocker**: Manages blocked sites list and applies blocking rules
- **UsageTracker**: Tracks time spent on websites
- **PomodoroManager**: Handles Pomodoro timer logic and notifications
- **PageBlocker**: Content script class that renders blocked page UI
- **PopupUi**: Manages popup interface and user interactions

### Message Passing
The extension uses Chrome's message passing API for communication between popup and background:
- `ADD_BLOCK`: Add a site to blocklist
- `REMOVE_BLOCK`: Remove a site from blocklist
- `SET_BLOCKER_ENABLED`: Toggle blocker on/off
- `START_POMODORO`: Start Pomodoro timer
- `STOP_POMODORO`: Stop Pomodoro timer

## License

This project is open source and available for personal use.

## Contributing

Contributions, issues, and feature requests are welcome!

## Version

Current version: 1.0
