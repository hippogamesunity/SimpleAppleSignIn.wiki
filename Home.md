### Welcome to Simple Apple Sign-In wiki!
The asset provides [Sign in with Apple] using OAuth 2.0 for Android, iOS, Windows, macOS, Universal Windows Platform (UWP) and WebGL apps made with Unity.

### Benefits
* Cross-platform user auth for cross-platform games and apps
* No plugins, no 3rd party auth libs, no dependencies
* No impact to build size
* Get access tokens for integration with other Apple services
* More security for client-server apps (get an access token on a client, get all user data on a server to avoid **tampering**)
* [SFSafariViewController](https://developer.apple.com/documentation/safariservices/sfsafariviewcontroller) is used on iOS (required by App Store review)
* Deep linking for Windows (UNITY_STANDALONE_WIN)

### Alternatives
* Native iOS SDK
* `Sign in with Apple Plugin for Unity` which is based on native SDK and works only on iOS, tvOS and macOS

### Terminology
* `URI` is a uniform resource identifier.
* `URL` is a uniform resource locator. URL is the subset of URI, it identifies the web address or location of a unique resource.
* `Custom URI scheme` is the first part of a URI before `:`, it's used to determine an app that should be activated with **deep linking**. The second part of a URI is `path`, it can be used to pass additional parameters to the app. For example, `simple.oauth:/oauth2/google` has `simple.oauth` scheme and `/oauth2/google` path. Note that `path` should begin with a single slash, which is different from regular HTTP URLs.
* `Protocol` for Universal Windows Platform is the same thing as `Custom URI scheme` for Android and iOS.
* `OAuth` is [Open Authorization](https://oauth.net/) protocol.
* Apple `Authorization Endpoint` is Apple OAuth service where users can safely sign in.
* `Return URL`) is used by Apple `Authorization Endpoint` to safely return data to your website (like auth codes, access tokens).
* `OAuth Redirect` is a process of passing parameters with `Redirect URI`, it's considered to be a more secure way to transfer data.
* `Authorization Middleware` is my implementation of an intermediary between Apple and your app.

### Understanding how it works
- Your app navigates users to Apple `Authorization Endpoint` using a default web browser (embedded webviews are not allowed)
- Users perform sign-in using their login and password
- Apple `Authorization Endpoint` redirects users to `Return URL` (which is `Authorization Middleware`) and provides an authorization `code` (as well as other user data like `id_token` and user info)
- `Authorization Middleware` transmits data to your app (using deep linking when possible)
- The app exchanges `code` for `access token` (and receives `id_token` as well)

### Preconditions
* For **Android, iOS, macOS, Windows and UWP** (platforms that support deep linking): **COME UP WITH** your `Custom URI scheme` (or `Protocol`). It MUST contain the period symbol `.` and small alphanumeric symbols only (no spaces, no undercores). In my example it is `simple.oauth`, but it can be ` jelly.bean` (**note** that `Custom URI scheme` is not the same as your actual package name or bundle id).
* For **Android, iOS, UWP**: enable deep linking as described in Unity [documentation](https://docs.unity3d.com/Manual/deep-linking.html) or as described below.
* For **Android**: create `AndroidManifest.xml` inside `Assets/Plugins/Android/`, **SET** your `Custom URI scheme` inside, like `<data android:scheme="simple.oauth" />`. You can use `AndroidManifestExample.xml` from the asset as an example, just copy, rename and edit. **AGAIN, DON'T FORGET TO REPLACE** `simple.oauth` with your `Custom URI scheme`!
* For **iOS and macOS**: navigate to `Player Settings > Other > Configuration` and add your `Custom URI scheme` to `Supported URL schemes`. In Xcode, make sure that the URL scheme is added ([Register your URL scheme](https://developer.apple.com/documentation/xcode/defining-a-custom-url-scheme-for-your-app#Register-your-URL-scheme)).
* For **Universal Windows Platform**: navigate to `Player Settings > Publishing Settings` and set `Protocol` (it **MUST** contain a period symbol, for example `simple.oauth`), then enable `InternetClient` in `Capabilities`.
* For **Windows**: refer to [Settings for Windows](https://github.com/hippogamesunity/SimpleAppleSignIn/wiki/Settings-for-Windows) section

### Setup steps
1) Visit [App Store Connect](https://appstoreconnect.apple.com/), create a new account if needed
2) Create a new app if needed (or use an existing app)
3) Visit [Apple Developer > Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/identifiers/list)
4) Select your app and enable `Sign In with Apple` in `Capabilities` (configure if needed)
5) Return to `Certificates, Identifiers & Profiles` and press `Register a new identifier`
6) Select `Services IDs` and press `Continue`
7) Fill `Description` and `Identifier` and press `Register`
8) Return to `Certificates, Identifiers & Profiles` and select your service identifier
9) Enable `Sign In with Apple` and press `Configure`
10) Select `Primary App ID`, add `hippogames.dev` to `Domains and Subdomains`, add `https://hippogames.dev/api/oauth/apple_redirect` to `Return URLs` (later you can replace it with your website)
11) Save changes
12) Return to `Certificates, Identifiers & Profiles` and select the `Keys` section
13) Perform `Register a New Key` with `Sign in with Apple` enabled and configured
14) Download p8 private key
15) Copy `Key ID` (10 digits)
16) Copy `Team ID` at the bottom top (10 digits)
17) Return to Unity and configure `Resources/AppleAuthSettings.asset`
	- set `Client ID` which is `Identifier` from Step 7
	- set `Team ID` from Step 16
	- set `Private Key Id` from Step 15
	- set `Private Key` (copy entire content of the p8 file downloaded in Step 14) 
	- set `Custom URI Scheme` from Preconditions

### Checklist
- [x] `Custom URI scheme` is picked, and it has a different value than `simple.oauth`
- [x] `Custom URI scheme` is set in 3 places: [1] Apple service ID (`Return URLs`), [2] Resources/AppleAuthSettings.asset, [3] your application manifest (AndroidManifest.xml for Android, `Supported URL schemes` for iOS, `Protocol` for UWP)
- [x] `Resources/AppleAuthSettings.asset` contains valid settings different from that come with the asset

### Usage
1) Check our `Example` scene and C# code of `Example.cs`
2) Create an instance of `AppleAuth`
3) Call `AppleAuth.SignIn` or `AppleAuth.GetAccessToken`
4) Create `OnSignIn` or `OnGetAccessToken` callbacks
5) Build and test
6) Write a review on the Asset Store :)

### Best practices
* Call `AppleAuth.SignIn` with `caching: true` to return cached `UserInfo`
* Call `GoogleAuth.SignIn` with `caching: false` to request `UserInfo` from Google
* Call `AppleAuth.GetAccessToken` instead of `GoogleAuth.SignIn` if you need an access token only (and don't need `UserInfo`)
* You can use `AppleAuth.SavedAuth` to get `TokenResponse` or `UserInfo` (don't forget to check all values for null)
* Disable debug logs for production by setting `GoogleAuth.DebugLog = false`

### Next steps (optional)
* You can add extra access scopes in `Resources/GoogleAuthSettings.asset`
* If you have a backend (server), send `TokenResponse` to it (to avoid tapmering user data when sending from clients to your server)
* Validate `JSON Web Token (JWT)` encoded in `TokenResponse.IdToken` on your server (refer to `JWT` class for parsing and signature validation example)
* For **Editor and Windows (optional)**, you can modify `StandaloneTemplate.html` (used by the loopback flow) to edit the message "Success! Please close the browser tab and return to the app."
* For **Windows**, check [Settings for Windows](https://github.com/hippogamesunity/SimpleGoogleSignIn/wiki/Settings-for-Windows)
* For **WebGL**, consider deploying your own `Authorization Middleware`
* You can use this asset with `async` methods, just refer to `GoogleAuthAsync.cs` for examples

### Can I trust Authorization Middleware? Is it secure to use a 3rd party service?
* `Authorization Middleware` can't exchange `code` for `access token` without knowing both `client secret` and `code verifier`. Only the app itself can exchange `code` for `access token`.
* You can implement your own trusted  `Authorization Middleware`. Please feel free to request ASP.NET source codes from me.
* You can hire me to setup your own trusted `Authorization Middleware`.

### Notes
* Google OpenID is not the same as Play Games ID (Google Play Game Services), but they both have the same user email
* Don't use default credentials that come with the asset in production, they are for test purposes only and can be disabled/blocked
* You can use the same `iOS` credentials for Android, iOS, Windows and UWP
* Check [Manual cancellation](https://github.com/hippogamesunity/SimpleGoogleSignIn/wiki/Manual-cancellation) if needed

### Known issues
* [AndroidManifest.xml workaround for Unity 2022](https://forum.unity.com/threads/deep-linking-in-unity-2022-the-app-is-restarted.1447300/)
* Some web browsers may block deep links by default. Test on another device or browser if redirecting doesn't happen.
* For security reasons Google allows OAuth in trusted browsers only. Requests from embedded browsers (web views) and emulators may be blocked.
* When using deep linking for **Windows**, `Force Single Instance` should be enabled in `Player Settings`.
* When using the loopback flow for **Editor and Windows (optional)**, HttpListener is blocking the main thread if `Run In Background` is unset. To avoid this, set `Run In Background` in `Player Settings`.
* The App Store review team may reject your app with the reason "poor user experience" if you're using `Sign in with Google` as a primary method. Implement [Sign in with Apple](https://docs.unity.com/ugs/manual/authentication/manual/platform-signin-apple) as a primary method or implement the functionality to create user accounts inside the app.

### Support
* [FAQ & Troubleshooting](https://github.com/hippogamesunity/SimpleGoogleSignIn/wiki/FAQ-&-Troubleshooting)
* [Discord](https://discord.gg/4ht2AhW)

### Links
* For Mobile & Desktop: https://developers.google.com/identity/protocols/oauth2/native-app
* For WebGL: https://developers.google.com/identity/protocols/oauth2/javascript-implicit-flow
* Samples: https://github.com/googlesamples/oauth-apps-for-windows