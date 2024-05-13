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
* `Custom URI scheme` is the first part of a URI before `:`, it's used to determine an app that should be activated with **deep linking**. The second part of a URI is `path`, it can be used to pass additional parameters to the app. For example, `simple.oauth:/oauth2/apple` has `simple.oauth` scheme and `/oauth2/apple` path. Note that `path` should begin with a single slash, which is different from regular HTTP URLs.
* `Protocol` for Universal Windows Platform is the same thing as `Custom URI scheme` for Android and iOS.
* `OAuth` is [Open Authorization](https://oauth.net/) protocol.
* Apple `Authorization Endpoint` is Apple OAuth service where users can safely sign in.
* `Redirect URI` (the same as `Return URL`) is used by Apple `Authorization Endpoint` to safely return data to your website (auth code, id token, user info).
* `OAuth Redirect` is a process of passing parameters with `Redirect URI`, it's considered to be a more secure way to transfer data.
* `Authorization Middleware` is my implementation of an intermediary between Apple and your app.

### Understanding how it works
- Your app navigates users to Apple `Authorization Endpoint` in a web browser
- Users perform sign-in using their login and password
- Apple `Authorization Endpoint` redirects users to `Return URL` (which is `Authorization Middleware`) and provides an authorization `code` (which can be later exchanged for `access_token`), `id_token` (if requested) and user info like `first_name`, `last_name` and `email` (if requested and only once at first sign-in)
- `Authorization Middleware` transmits `code` and user info to your app (using deep linking when possible)
- The app exchanges `code` for `access token` (and may receive `id_token` as well) by creating JWT signed with p8 private key (ES256)

### Preconditions
* For **Android, iOS, macOS, Windows and UWP** (platforms that support deep linking): **COME UP WITH** your `Custom URI scheme` (or `Protocol`). It MUST contain the period symbol `.` and small alphanumeric symbols only (no spaces, no undercores). In my example it is `simple.oauth`, but it can be ` jelly.bean` (**note** that `Custom URI scheme` is not the same as your actual package name or bundle id).
* For **Android, iOS, UWP**: enable deep linking as described in Unity [documentation](https://docs.unity3d.com/Manual/deep-linking.html) or as described below.
* For **Android**: create `AndroidManifest.xml` inside `Assets/Plugins/Android/`, **SET** your `Custom URI scheme` inside, like `<data android:scheme="simple.oauth" />`. You can use `AndroidManifestExample.xml` from the asset as an example, just copy, rename and edit. **AGAIN, DON'T FORGET TO REPLACE** `simple.oauth` with your `Custom URI scheme`!
* For **iOS and macOS**: navigate to `Player Settings > Other > Configuration` and add your `Custom URI scheme` to `Supported URL schemes`. In Xcode, make sure that the URL scheme is added ([Register your URL scheme](https://developer.apple.com/documentation/xcode/defining-a-custom-url-scheme-for-your-app#Register-your-URL-scheme)).
* For **Universal Windows Platform**: navigate to `Player Settings > Publishing Settings` and set `Protocol` (it **MUST** contain a period symbol, for example `simple.oauth`), then enable `InternetClient` in `Capabilities`.
* For **Windows**: refer to [Settings for Windows](https://github.com/hippogamesunity/SimpleAppleSignIn/wiki/Settings-for-Windows) section

### Setup steps
1) Visit [App Store Connect](https://appstoreconnect.apple.com/), create a new account if needed
2) Create a new app if needed, or use an existing app (currently sign-in works for unpublished apps)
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
16) Copy `Team ID` at the top right (10 digits)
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
* Call `AppleAuth.SignIn` with `caching: true` to return cached `UserInfo`.
* Call `AppleAuth.GetAccessToken` instead of `AppleAuth.SignIn` if you need an access token only (and don't need `UserInfo`).
* You can use `AppleAuth.SavedAuth` to get `TokenResponse` or `UserInfo` (don't forget to check all values for null).
* Disable debug logs for production by setting `AppleAuth.DebugLog = false`.
* Check [Manual cancellation](https://github.com/hippogamesunity/SimpleAppleSignIn/wiki/Manual-cancellation) if needed.

### Security concerns
* It's recommended to deploy your own website instead of `Authorization Middleware` to handle sensitive data. Refer to [Authorization Middleware](https://github.com/hippogamesunity/SimpleAppleSignIn/wiki/Authorization-Middleware) article that describes how it works. You can also request `Authorization Middleware` source code (C# ASP.NET controller) as an example.
* Another concern is storing p8 `Private Key` inside the app, and the solution is moving all code responsible for exchanging access tokens (`AppleAuth.PerformCodeExchange`) to your backend.
* You can implement `id_token` [signature validation](https://developer.apple.com/documentation/sign_in_with_apple/fetch_apple_s_public_key_for_verifying_token_signature).

### Known issues
* Apple only returns the user object the first time the user authorizes the app. Validate and persist this information from your app to your server. Subsequent authorization requests do not contain the user object, however, the user's email is provided in the identity token for all requests ([more info](https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_js/configuring_your_webpage_for_sign_in_with_apple#3331292)). For debugging, you can get user name again by visiting `Apple ID > Sign-In and Security > Sign in with Apple > Select app > Stop using Sign in with Apple`. Alternatively, Apple will return user name again after revoking access tokens.
* When using deep linking for **Windows**, `Force Single Instance` should be enabled in `Player Settings`.
* The App Store review team may reject your app if you don't use native SDK for `Sign in with Apple`.
* `BouncyCastle.Crypto.dll` is used to create JWT signed with ES256 (`client_secret` required for making API calls). This results in build size overhead. No .NET alternatives found yet.
* Validating `id_token` signature is not implemented yet. `BouncyCastle.Crypto.dll` can be used for this.

### Support
* [Discord](https://discord.gg/4ht2AhW)

### Links
* [Request an authorization](https://developer.apple.com/documentation/sign_in_with_apple/request_an_authorization_to_the_sign_in_with_apple_server)
* [Generate and validate tokens](https://developer.apple.com/documentation/sign_in_with_apple/generate_and_validate_tokens)
* [JWT.io](https://jwt.io/)