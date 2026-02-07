# TGEX 2026 Scavenger Hunt

A mobile-first web app for running a scavenger hunt with NFC tags!

## How It Works

1. **Participants** open the website on their phone
2. **NFC tags** are placed at various stations around the venue
3. When participants **tap their phone** on an NFC tag, the corresponding task is checked off
4. Once **all tasks are complete**, they go to the Prize Redemption table
5. Tapping the **Prize NFC tag** claims their prize and locks them out from playing again

## Setup Instructions

### 1. Host the Website

You need to host these files on a web server. Options:
- **GitHub Pages** (free) - Upload to a GitHub repo and enable Pages
- **Netlify** (free) - Drag and drop the folder
- **Vercel** (free) - Connect your repo
- **Your own server** - Just serve the static files

**Important:** The site should use HTTPS for the best mobile experience.

### 2. Customize the Checkpoints

Open `index.html` and find the `CHECKPOINTS` array near the top of the `<script>` section:

```javascript
const CHECKPOINTS = [
  {
    id: 'table1',           // Unique ID (used in NFC URL)
    name: 'Welcome Booth',  // Display name
    hint: 'Start here!'     // Hint text shown to users
  },
  // Add more checkpoints...
];
```

Add, remove, or modify checkpoints as needed. Each checkpoint needs:
- `id` - A unique identifier (lowercase, no spaces) - this is what goes in the NFC tag URL
- `name` - The display name users will see
- `hint` - A helpful hint about where to find it or what to do

### 3. Program Your NFC Tags

Each NFC tag should be programmed with a URL that includes a `checkpoint` parameter:

| Station | NFC Tag URL |
|---------|-------------|
| Welcome Booth | `https://yoursite.com/?checkpoint=table1` |
| Photo Challenge | `https://yoursite.com/?checkpoint=table2` |
| Trivia Corner | `https://yoursite.com/?checkpoint=table3` |
| Mystery Station | `https://yoursite.com/?checkpoint=table4` |
| Final Challenge | `https://yoursite.com/?checkpoint=table5` |
| **Prize Redemption** | `https://yoursite.com/?checkpoint=prize` |

**To program NFC tags:**
- On **Android**: Use "NFC Tools" app (free on Play Store)
- On **iPhone**: Use "NFC Tools" app (free on App Store)
- Write a "URL" record with the appropriate URL

### 4. Create App Icons (Optional)

For the best mobile experience (PWA install), create two icon files:
- `icon-192.png` (192x192 pixels)
- `icon-512.png` (512x512 pixels)

Place them in the same folder as `index.html`.

## Testing

1. Open the website on your phone
2. Use the `?checkpoint=table1` URL parameter to simulate an NFC tap
3. Repeat for each checkpoint
4. Test the prize redemption with `?checkpoint=prize`
5. Use the **Reset** button (top right) to clear progress and test again

## Mobile Compatibility

### iOS (iPhone)
- Safari automatically detects NFC tags and opens URLs
- Works on iPhone 7 and newer
- No special app needed - just hold phone near NFC tag

### Android
- Chrome automatically handles NFC URLs
- Works on most Android phones with NFC
- Some phones may need NFC enabled in settings

## Troubleshooting

**NFC not working?**
- Make sure NFC is enabled on the phone
- Hold the phone close to the tag (within 1-2 cm)
- On iPhone, hold the top of the phone near the tag
- On Android, the NFC antenna location varies by model

**Progress not saving?**
- Make sure the browser allows localStorage
- Don't use incognito/private mode

**Can't install as app?**
- The site must be served over HTTPS
- The manifest.json must be accessible

## Files

```
scavenger-hunt/
├── index.html      # Main app (all-in-one HTML/CSS/JS)
├── manifest.json   # PWA manifest for "Add to Home Screen"
├── icon-192.png    # App icon (you need to create this)
├── icon-512.png    # App icon (you need to create this)
└── README.md       # This file
```

## Customization Ideas

- Change the color scheme in the CSS `:root` variables
- Add sound effects when completing checkpoints
- Add a timer/countdown feature
- Add team names/registration
- Connect to a backend to track all participants

Enjoy your scavenger hunt! 🎉
