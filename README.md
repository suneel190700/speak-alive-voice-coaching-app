# Speak Alive

A daily voice and conversation practice app: guided voice workout, one-minute recordings with voice measurements, word check for speed and filler words, conversation starters, mood check-in, thought reset, small daily goals and progress charts.

All data stays on your phone. Nothing is sent to a server.

## 1. Home-screen app (use this every day)

The app is a single web page (`index.html`) hosted free with GitHub Pages.

**Turn on hosting (one time):** on GitHub, open this repository → **Settings** → **Pages** → under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)** → **Save**. After a minute the site is live at **https://suneel190700.github.io/speak-alive-voice-coaching-app/**

**Install on iPhone:** open that link in **Safari** → tap **Share** → **Add to Home Screen** → **Add**. Open Speak Alive from its icon and allow the microphone when asked.

**Move your data from the Claude version:** in the Claude version, go to Progress → Backup → **Copy backup**. In the home-screen app, go to Progress → Backup, paste it into *Restore*, and tap **Restore**. (Streaks, moods, goals and stats move; recording audio stays where it was.)

## 2. Native iPhone app (optional, needs a Mac)

The `ios-app` folder is a Capacitor project that wraps the same page in a real iPhone app, adding:
- real daily **notifications** for your reminder
- Apple's own **speech-to-text** for the word check

### Build and install on your iPhone (free Apple ID)

1. On your Mac, install **Xcode** from the App Store, and **Node.js 24 or newer** from nodejs.org.
2. Download this repository (green **Code** button → **Download ZIP**), unzip it, and open Terminal in the `ios-app` folder.
3. Run:
   ```
   npm install
   npm run sync
   npm run open
   ```
   Xcode opens the project.
4. In Xcode: click **App** in the left sidebar → **Signing & Capabilities** → tick *Automatically manage signing* → **Team**: *Add an Account…* and sign in with your Apple ID, then pick "(Personal Team)".
   If Xcode says the bundle identifier is taken, change `com.speakalive.practice` to something unique, like `com.yourname.speakalive`.
5. Plug in your iPhone with a cable, unlock it, and pick it at the top of Xcode. Press **▶ Run**.
6. On the iPhone the first time: **Settings → General → VPN & Device Management** → tap your Apple ID → **Trust**. Also turn on **Settings → Privacy & Security → Developer Mode** if iOS asks.

With a free Apple ID the app stops opening after **7 days**. Plug in and press Run again to renew it (your data stays). A paid Apple Developer account ($99/year) removes that limit and allows TestFlight and the App Store.

### After changing `index.html`

Run `npm run sync` in `ios-app`, then **Run** again in Xcode.

## Notes

- Voice measurements (speed, pitch variety, pauses) are calculated on the phone and are estimates, best for comparing yourself over time.
- The AI coach only works inside the Claude version for now. Adding it to the home-screen or native app needs a small server to hold an API key safely.
