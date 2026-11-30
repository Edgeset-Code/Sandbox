# NFC Launcher

Tap an NFC tag on an Android tablet to play a video, a photo slideshow, or web content. The content can be stored on the tablet or loaded from your own web server.

## 1. Put it online (once)

Web NFC only works in **Chrome on Android**, and only from an **https://** address. Upload this folder to any https host. GitHub Pages works well (for example `edgeset-code.github.io/nfc/`).

Files to upload: `index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`. `content.json` is only an example. You only need it if you use server content (step 4).

## 2. Set up the tablet

1. Turn on NFC: Android Settings, then Connected devices (or Connections), then NFC.
2. Open the address in Chrome. Tap the ⋮ menu and choose **Install app** (or **Add to Home screen**). It then opens full screen like a normal app.
3. Open the app, tap **Start scanning**, and allow NFC when Chrome asks. After that, scanning starts by itself every time the app opens.

## 3. Assign tags

1. Tap the ⚙ in the top-right corner.
2. **Library**: tap **Add videos or photos** and choose files from the tablet. They're copied into the app, so they play with no internet.
3. **Tags**: tap **Add a tag** (or just hold any tag to the tablet while this screen is open). Give it a name, then choose either:
   - **Files on this tablet**: pick one or more. They play in the order you pick them, and photos advance automatically.
   - **A web link**: a video file, a photo, a web page, or a YouTube link.
4. Optional: tick **Also write a link onto the tag**. The tag will then open the app even when the app is closed or the tablet is on another screen. This erases whatever was stored on the tag before.

## 4. Content from your web server (optional)

Put a JSON file on your server and enter its address under **Settings, Content from your web server**. The tablet checks it every 5 minutes, so you can change what a tag plays without touching the tablet. See `content.json` for the format:

```json
{
  "tags": {
    "04:A1:B2:C3:D4:E5:F6": { "title": "Welcome video", "type": "video", "src": "media/welcome.mp4" },
    "04:11:22:33:44:55:66": { "title": "Slideshow", "loop": true, "imageSec": 6,
      "items": [ { "type": "image", "src": "media/photo1.jpg" }, { "type": "video", "src": "media/clip.mp4" } ] }
  }
}
```

- The tag ID is shown in the app when you scan a tag.
- `type` can be `video`, `image`, `page` (shown inside the app), `youtube`, or `open` (opens in the browser). If you leave it out, the app works it out from the file extension.
- Relative paths like `media/welcome.mp4` are read relative to the JSON file's location.
- If the JSON is on a different domain from the app, the server needs to send the header `Access-Control-Allow-Origin: *`.
- If a tag is set up both on the tablet and on the server, the tablet's setting wins.

## 5. Kiosk tips

- **Settings, Lock**: set a PIN so visitors can't open the setup screen.
- Android **App pinning** (Settings, then Security) locks the tablet to this app.
- **Keep the screen on** is enabled by default. Keep the tablet plugged in.
- Turn off **Show a button for each tag on the start screen** if you only want tags to work.

## Things to know

- **Where to hold the tag:** the NFC reader is usually near the middle or top of the back of the tablet. Small tags need to be held flat and close.
- **Sound:** a video that starts right after the app opens from a tag (while the app was closed) may start muted. Tap **Tap for sound**. Once you've touched the app, videos play with sound.
- **Web pages:** some sites block being shown inside other apps. Use the **Open page** button, or set that tag's type to "opened in the browser".
- **Backups** (Settings, Backup) save tags and settings but not the video and photo files. On a new tablet, add files with the same names and the tags will find them.
- **Storage:** if Android warns it may clear files, tap **Protect my files** under Settings, Storage. Installing the app to the home screen usually takes care of this.
- **Video formats:** MP4 (H.264) is the safest choice.
