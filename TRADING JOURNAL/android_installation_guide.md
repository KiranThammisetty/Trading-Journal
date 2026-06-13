# Guide: Installing DeltaTrade on Android

Since DeltaTrade is a fully client-side application (storing data locally in `IndexedDB`/`LocalStorage`), you have two main ways to install it on an Android device:

---

## Method 1: Progressive Web App (PWA) Installation (Recommended)
This is the **easiest and fastest** method. Since the application already has a service worker (`sw.js`) and a web app manifest (`manifest.json`), it can be installed directly from Google Chrome on Android.

### 1. Host the App Online (Free)
Chrome requires a secure HTTPS origin to install a PWA. You can host the folder for free on static hosting sites like:
- **GitHub Pages** (Easiest if you use git)
- **Vercel** or **Netlify** (Drag-and-drop the folder to deploy)
- **Firebase Hosting**

### 2. Install on Android
1. Open Google Chrome on your Android device.
2. Navigate to your hosted URL (e.g., `https://your-journal.vercel.app`).
3. Chrome will automatically prompt you with a banner: **"Add DeltaTrade to Home Screen"** or **"Install app"**.
4. If you don't see the prompt, tap the **three dots menu (⋮)** in the top right of Chrome and select **"Install app"** (or **"Add to Home screen"**).
5. The application will now appear on your home screen and app drawer, launching in full-screen standalone mode without the browser UI.

---

## Method 2: Access & Test Locally (Without Hosting)
If you want to test the app on your Android phone *locally* before deploying:

### Option A: Local Wi-Fi (Requires Chrome flag)
1. Find your computer's local IP address (e.g., `192.168.1.15`).
2. Make sure both your PC and Android phone are on the **same Wi-Fi network**.
3. On your phone, navigate to `http://192.168.1.15:8000/index.html` (replace with your PC's IP and server port).
4. Because this is an `http` address, Chrome won't let you install it by default. To bypass this for testing:
   - On Android Chrome, go to `chrome://flags/#unsafely-treat-insecure-origin-as-secure`.
   - Enable the flag and add `http://192.168.1.15:8000` to the text input.
   - Relaunch Chrome. You can now install the app.

### Option B: USB Debugging & Port Forwarding
1. Connect your Android phone to your PC via USB and enable **USB Debugging** in Developer Options.
2. On your PC, open Chrome and navigate to `chrome://inspect/#devices`.
3. Click **Port Forwarding...**. Add port `8000` mapping to `localhost:8000`.
4. On your phone Chrome, navigate to `http://localhost:8000`. It will inspect your PC's local server.
5. Chrome treats `localhost` as a secure origin, allowing you to install the PWA immediately.

---

## Method 3: Convert to a Native Android App APK (Capacitor)
If you want to compile a standalone **`.apk`** file that you can install directly, you can wrap the project in **Capacitor**.

> [!NOTE]
> This requires you to have **Node.js**, **Java JDK**, and **Android Studio** installed on your PC to compile the APK.

### Step-by-Step Package Setup:

1. **Initialize npm** in your project folder:
   ```bash
   npm init -y
   ```

2. **Install Capacitor CLI and Core**:
   ```bash
   npm install @capacitor/core @capacitor/cli
   ```

3. **Initialize Capacitor Config**:
   ```bash
   npx cap init DeltaTrade com.yourname.deltatrade --web-dir=.
   ```
   *(Ensure `--web-dir=.` points to the directory containing your `index.html` and assets).*

4. **Install Android Platform**:
   ```bash
   npm install @capacitor/android
   npx cap add android
   ```

5. **Open in Android Studio**:
   ```bash
   npx cap open android
   ```
   This will open the project in Android Studio. From there, you can run it on an emulator/connected device, or build a signed APK via **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

---

## Important Note on `index_v8.html` vs `index.html`
- Currently, only `index.html` registers the service worker (`sw.js`) and imports the `manifest.json`.
- If you prefer the **V8 version** (`index_v8.html`) to be your main Android app, we should add PWA support to it by:
  1. Linking `manifest.json` in the `<head>` of `index_v8.html`.
  2. Registering the service worker at the bottom of `index_v8.html`.
  3. Setting `"start_url": "./index_v8.html"` in `manifest.json`.
