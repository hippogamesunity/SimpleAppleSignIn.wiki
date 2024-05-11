Unity doesn't support deep linking for Windows (UNITY_STANDALONE_WIN).

### Option 1 (default): Deep Linking Agent
- You should enable `Force Single Instance` in `Player Settings` to use this option. The app will register `URL Protocol` in Registry and create `Deep Linking Agent` that will bypass an auth code to the app. The app will be resumed automatically after sign-in.
If your app is available for both Windows (UNITY_STANDALONE_WIN) and UWP (UNITY_WSA), it's recommended to create different credentials with different `Custom URI Scheme` (to avoid conflicts).
- `.NET Framework` should be used instead of `.NET Standard` because Registry is used with this option.

### Option 2 (unsupported): Loopback Flow