# Siri Ride for iPhone

Open SiriRide.xcodeproj in Xcode 27.3 on your Mac. In Xcode Settings, add your Apple Account if needed. Select the SiriRide target, open Signing & Capabilities and choose your Personal Team. If the bundle ID is unavailable, give it a unique suffix. Connect and trust your iPhone, enable Developer Mode on it, select the phone as the run destination and press Command-R.

Tap Start, choose a screenshot if needed, then type a question or use keyboard dictation. Tap Ask Joy. The speaker button enables spoken replies. Stop clears the session. The app processes text from one selected image at a time and sends at most the first 1,800 characters and 550 question characters to Apple's on-device model. Avoid screenshots with sensitive details. Check guidance before acting.

Requires iOS 26 or later. AI answers require a supported iPhone with Apple Intelligence enabled, the model downloaded and a supported language. Without it, you can extract and copy text. This prototype has no live screen stream, automatic taps, Skydive connection or Siri integration. An unsigned build was checked using the iOS 27.3 SDK. Device testing is pending.

Artwork adapted from https://github.com/fundotinc/joyride (MIT license included in App/LICENSE.txt).
