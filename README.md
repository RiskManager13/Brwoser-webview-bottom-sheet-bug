Web Browser Bottom Sheet becomes unresponsive after opening a transaction from History

Description
After opening the built-in web browser (via bottom sheet) and then viewing any transaction from the History section, the browser interface becomes unresponsive:
The browser button remains visible and tappable, but tapping it does not reopen the bottom sheet.
The browser appears to be frozen or stuck in the background.
The issue persists until the app is force closed and reopened.

Expected Behavior
After viewing a transaction and returning to the main interface, the browser should remain fully functional.
The bottom sheet should always respond to user input, regardless of navigation history within the app.

Actual Behavior
The browser bottom sheet stops responding after viewing a transaction from the History section.
The button appears active, but no interface is shown when tapping it.
A full app restart is required to restore browser functionality.

Steps to Reproduce
Open the MyTonWallet Air app.
Tap the browser icon to open the in-app web browser (bottom sheet).
Dismiss or exit the browser.
Go to the Transaction History section and tap on any transaction.
Try opening the browser again via the webview bottom sheet.
Notice that the browser bottom sheet no longer opens.

Environment
Device: iPhone 13 Pro Max
OS: iOS 18.5
App Version: MyTonWallet Air 3.7.4 (209)
