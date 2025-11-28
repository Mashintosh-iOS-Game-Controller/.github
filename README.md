# Mashintosh

I'm building this because I hate carrying a physical controller around just to play casual games on my Mac. Existing remote apps usually just map keyboard keys or feel laggy, so I'm trying to do it the "right" way.

The goal is to turn an iPhone into a legitimate, system-level virtual gamepad. The Mac shouldn't know the difference between your phone and an Xbox controller.

## The Plan

I'm targeting **macOS 15+** to leverage the new `CoreHID` framework, which allows creating virtual devices in user space without messy kernel extensions.

### Tech Stack

* **Transport:** Custom UDP protocol on `Network.framework`. TCP is too slow for real-time input, so I'm implementing a jitter buffer to handle packet ordering manually.
* **Driver:** A standalone macOS menu bar app that acts as the receiver and feeds input to the OS via `CoreHID`.
* **Client:** iOS app using UIKit touch handling (for 120Hz prediction) wrapped in SwiftUI.

## Status

🚧 **Work in Progress.** 
