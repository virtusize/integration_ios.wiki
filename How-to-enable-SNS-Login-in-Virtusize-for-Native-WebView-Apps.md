## The Cause

Opening popup window links such as Facebook Login, Google Login, etc. doesn't work because the iOS WKWebView blocks them by default, so the SNS buttons are turned off when Virtusize is loaded on a WebView and you need to handle it by using the native Swift code. 
You can either integrate the SDK or implement the code on your own to enable and fix the SNS Login in Virtusize:

## Solution 1: SDK integration

### Step 1: Installation

#### Requirements

- iOS 10.3+
- Xcode 10.1+
- Swift 5.0+

If you'd like to continue using the older Version 1.x.x, refer to the branch [v1](https://github.com/virtusize/integration_ios/tree/v1).

#### CocoaPods

Install using the [CocoaPods](https://cocoapods.org) dependency manager. You can install it with the following command:

```bash
$ gem install cocoapods
```

To integrate Virtusize SDK into your Xcode project using CocoaPods, specify it in your `Podfile`:

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '10.3'
use_frameworks!

target '<your-target-name>' do
pod 'Virtusize', '~> 2.3.2'
end
```

Then, run the following command:

```bash
$ pod repo update
$ pod install
```

#### Swift Package Manager

Starting with the  `2.3.1` release, Virtusize supports installation via [Swift Package Manager](https://swift.org/package-manager/)

1. In Xcode, select **File** > **Swift Packages** > **Add Package Dependency...** and enter `https://github.com/virtusize/integration_ios.git` as the repository URL.
2. Select a minimum version of `2.3.2`
3. Click **Next**


#### Carthage

Install using the [Carthage](https://github.com/Carthage/Carthage) dependency manager. You can install it with the following command:

```bash
brew install carthage
```

To integrate Virtusize SDK into your Xcode project using Carthage, specify it in your `Cartfile`:

```bash
github "virtusize/integration_ios"
```

Then, run the following command:

```bash
$ carthage update
```

Follow `Carthage` [documentation](https://github.com/Carthage/Carthage#adding-frameworks-to-an-application) for further instruction on how to link the framework and build it.


### Step 2: Replace `WKWebview` that loads Virtusize with `VirtusizeWebView`

To fix and enable SNS login on the web version of Virtusize integration in your web view, please use this method: 

1. If you build your UI purely with UIKit, replace your `WKWebView` with **`VirtusizeWebView`** in your Swift file. If you use the WKWebViewConfiguration object to configure your web view, please access it from the closure like the example below.

   - Swift

   ```diff
   - var webView: WKWebView
   + var webView: VirtusizeWebView
   ```

   ```swift
   webView = VirtusizeWebView(frame: .zero) { configuration in
	   // access the WKWebViewConfiguration object here to customize it
	   
	   // If you want to allow cookie sharing between multiple VirtusizeWebViews,
	   // assign the same WKProcessPool object to configuration.processPool
	   configuration.processPool = WKProcessPool()
   }
   ```
   
2. If you build your UI with Xcode's Interface Builder, make sure that you set the Custom Class of your web view to **`VirtusizeWebView`** in the Identity inspector to fix SNS login in Virtusize.

   - Swift

   ```diff
   - @IBOutlet weak var webview: WKWebView!
   + @IBOutlet weak var webview: VirtusizeWebView!
   ```

   - Interface Builder
   
     ![](https://user-images.githubusercontent.com/7802052/121308895-87e3b500-c93c-11eb-8745-f4bf22bccdba.png)

## Solution 2: Code implementation

1. Execute a JavaScript code on your WKWebView to enable SNS buttons in Virtusize

```Swift
yourWebView.evaluateJavaScript("window.virtusizeSNSEnabled = true;")
```

2. Make sure your view controller confirm to WKUIDelegate and implement the code below

```Swift
yourWebView.uiDelegate = self

// ...

extension YourViewController: WKUIDelegate {
	func webView(
		_ webView: WKWebView,
		createWebViewWith configuration: WKWebViewConfiguration,
		for navigationAction: WKNavigationAction,
		windowFeatures: WKWindowFeatures
	) -> WKWebView? {
                guard let url = navigationAction.request.url else {
			return nil
		}

		if isExternalLinkFromVirtusize(url: url.absoluteString) {
			UIApplication.shared.open(url, options: [:])
			return nil
		}

		if navigationAction.targetFrame == nil && isLinkFromSNSAuth(url: url.absoluteString) {
			// swiftlint:disable line_length
			// By default, the Google sign-in page shows a 403 error: disallowed_useragent if you are visiting it within a web view.
			// By setting up the user agent, Google recognizes the web view as a Safari browser
			configuration.applicationNameForUserAgent = "Version/10.0 Mobile/14E5239e Safari/602.1"
			let popupWebView = WKWebView(frame: webView.frame, configuration: configuration)
			popupWebView.uiDelegate = self
			webView.addSubview(popupWebView)
			popupWebView.translatesAutoresizingMaskIntoConstraints = false
			NSLayoutConstraint.activate([
				popupWebView.topAnchor.constraint(equalTo: webView.topAnchor),
				popupWebView.leadingAnchor.constraint(equalTo: webView.leadingAnchor),
				popupWebView.trailingAnchor.constraint(equalTo: webView.trailingAnchor),
				popupWebView.bottomAnchor.constraint(equalTo: webView.bottomAnchor)
			])
			return popupWebView
		}
		
                // ...

                return nil
	}

        func webViewDidClose(_ webView: WKWebView) {
		webView.removeFromSuperview()
	}

	/// Checks if a URL is an external link from Virtusize to be open on the Safari browser
	private func isExternalLinkFromVirtusize(url: String?) -> Bool {
		return url != nil && (url!.contains("surveymonkey") || (url!.contains("virtusize") && url!.contains("privacy")))
	}

	/// Checks if a URL is a link from Virtusize SNS authentication
	private func isLinkFromSNSAuth(url: String?) -> Bool {
		return url != nil && url!.contains("virtusize") && (url!.contains("facebook") || url!.contains("google")) && url!.contains("oauth")
	}
}
```