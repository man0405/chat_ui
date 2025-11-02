# Chat UI Clone

A Flutter-based chat interface similar to Messenger or WhatsApp, demonstrating complex layouts with scrolling.
## Demo

<video width="640" controls>
	<source src="assets/demo.mp4" type="video/mp4">
	Your browser does not support the video tag. You can download the demo here: [assets/demo.mp4](assets/demo.mp4)
</video>

*If the video doesn't play on GitHub, view the README locally or open the file in a web browser that supports HTML5 video.*
## Features

### Core UI Components
- **ListView**: Scrollable message list with dynamic content
- **Row & Column**: Complex nested layouts for message bubbles and input area
- **Container**: Styled message bubbles with rounded corners and shadows

### Chat Functionality
- ✅ Dynamic message bubble UI with different styles for sent/received messages
- ✅ Scrollable message list with auto-scroll to latest message
- ✅ Message timestamps
- ✅ User avatars for received messages
- ✅ Text input field with emoji and attachment buttons
- ✅ Send button functionality
- ✅ Professional app bar with user info and action buttons
- ✅ Material Design 3 styling

### Message Bubble Design
- **Sent Messages**: Blue background, aligned to the right
- **Received Messages**: White background, aligned to the left with avatar
- **Rounded Corners**: Asymmetric corners for chat bubble effect
- **Shadows**: Subtle elevation for depth
- **Timestamps**: Display time in HH:MM format

## Technical Implementation

### Layout Structure
```
Scaffold
├── AppBar (User info, video/call buttons)
├── Body (Column)
│   ├── Expanded (Message List)
│   │   └── ListView.builder
│   │       └── MessageBubble widgets
│   └── Container (Input Area)
│       └── Row
│           ├── Add button
│           ├── TextField (message input)
│           ├── Emoji button
│           ├── Microphone button
│           └── Send button
```

### Key Features Demonstrated
1. **Complex Layouts**: Nested Row/Column widgets for sophisticated UI
2. **Scrolling**: ListView with ScrollController for programmatic scrolling
3. **State Management**: StatefulWidget with dynamic message list
4. **Responsive Design**: Flexible layouts that adapt to screen size
5. **Custom Widgets**: Reusable MessageBubble component

## Running the App

```bash
# Get dependencies
flutter pub get

# Run on your preferred device
flutter run

# Or run on a specific device
flutter run -d <device-id>
```

# Chat UI Clone

A Flutter-based chat interface similar to Messenger or WhatsApp, demonstrating complex layouts with scrolling.

## Features

### Core UI Components
- **ListView**: Scrollable message list with dynamic content
- **Row & Column**: Complex nested layouts for message bubbles and input area
- **Container**: Styled message bubbles with rounded corners and shadows

### Chat Functionality
- ✅ Dynamic message bubble UI with different styles for sent/received messages
- ✅ Scrollable message list with auto-scroll to latest message
- ✅ Message timestamps
- ✅ User avatars for received messages
- ✅ Text input field with emoji and attachment buttons
- ✅ Send button functionality
- ✅ Professional app bar with user info and action buttons
- ✅ Material Design 3 styling

### Message Bubble Design
- **Sent Messages**: Blue background, aligned to the right
- **Received Messages**: White background, aligned to the left with avatar
- **Rounded Corners**: Asymmetric corners for chat bubble effect
- **Shadows**: Subtle elevation for depth
- **Timestamps**: Display time in HH:MM format

## Technical Implementation

### Layout Structure
```
Scaffold
├── AppBar (User info, video/call buttons)
├── Body (Column)
│   ├── Expanded (Message List)
│   │   └── ListView.builder
│   │       └── MessageBubble widgets
│   └── Container (Input Area)
│       └── Row
│           ├── Add button
│           ├── TextField (message input)
│           ├── Emoji button
│           ├── Microphone button
│           └── Send button
```

### Key Features Demonstrated
1. **Complex Layouts**: Nested Row/Column widgets for sophisticated UI
2. **Scrolling**: ListView with ScrollController for programmatic scrolling
3. **State Management**: StatefulWidget with dynamic message list
4. **Responsive Design**: Flexible layouts that adapt to screen size
5. **Custom Widgets**: Reusable MessageBubble component



## Running the App

```bash
# Get dependencies
flutter pub get

# Run on your preferred device
flutter run

# Or run on a specific device
flutter run -d <device-id>
```

## Project Structure

```
lib/
└── main.dart          # Main application with ChatScreen and MessageBubble
```

## Mock Data

The app includes 10 pre-loaded messages demonstrating a realistic conversation about planning a hiking trip. You can add new messages by typing in the input field and clicking the send button.

## UI Components Used

- **ListView.builder**: Efficient scrolling for message list
- **Row**: Horizontal layouts for message bubbles and input area
- **Column**: Vertical layouts for message structure
- **Container**: Styled containers for bubbles and input field
- **TextField**: Text input with custom styling
- **IconButton**: Interactive buttons for actions
- **BoxDecoration**: Rounded corners, shadows, and colors

## Outcome

A fully functional mock chat interface with:
- Smooth scrolling
- Professional design
- Interactive message sending
- Realistic chat appearance
- Clean, maintainable code structure

---

Created as part of Flutter UI development learning project.

