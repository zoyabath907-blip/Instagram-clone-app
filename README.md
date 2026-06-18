# Instagram Clone 📸

A fully functional Instagram clone web app built with vanilla HTML, CSS, and JavaScript. Share photos and videos, like posts, comment, and follow users - all in a single HTML file!

**Creator:** Rafiqat Ali, Kashmir  
**Social:** [@rafiqat.khatana](https://instagram.com/rafiqat.khatana) | [YouTube: Soulreaper8-v3c](https://youtube.com/@Soulreaper8-v3c)

---

## ✨ Features

### Core Features
- 📱 **Responsive Design** - Perfect on mobile, tablet, and desktop
- 📸 **Photo & Video Upload** - Share images and videos from your device
- ❤️ **Like & Save Posts** - Interact with posts from your feed
- 💬 **Comments** - Comment on any post (demo data included)
- 👤 **User Profile** - Customize your profile with bio and avatar
- 📖 **Stories** - View demo stories from other users
- 🔍 **Explore** - Discover photos in a grid layout
- 🔔 **Activity Feed** - See who liked or commented on your posts

### Technical Features
- ✅ **Single File** - No dependencies, everything in one HTML file
- 💾 **LocalStorage** - All data saved locally in your browser
- 🎨 **Dark Mode Ready** - Light theme with dark mode support structure
- ⚡ **Fast & Light** - ~35KB total, instant loading
- 📱 **Mobile First** - Optimized for phone screens
- 🎥 **Video Support** - Upload and play videos with controls

---

## 🚀 Quick Start

### Method 1: Direct File
1. Download `instagram-clone.html`
2. Double-click to open in your browser
3. Start posting!

### Method 2: Web Server (Recommended)
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js http-server
npx http-server

# Using Live Server in VS Code
# Install extension and right-click → Open with Live Server
```

---

## 📝 How to Use

### Creating a Post
1. Tap the **+ button** in the bottom navigation
2. Select a **photo or video** from your device
3. Write a **caption** (optional)
4. Tap **Share** to post to your feed

### Editing Profile
1. Tap the **profile icon** (bottom right)
2. Tap **Edit Profile**
3. Change your name, bio, or profile photo
4. Tap **Done**

### Interacting with Posts
- **Like:** Tap the heart icon or double-tap the image
- **Comment:** Tap the comment icon, type, and post
- **Save:** Tap the bookmark icon

### View Activity
- Tap the **activity/notification icon** to see interactions

---

## 🎯 Demo Data

The app comes with sample posts and users:
- **Your Profile:** Rafiqat Ali (customizable)
- **Sample Posts:** 3 demo posts from your profile
- **Sample Users:** 7 other users with posts
- **Sample Stories:** 6 users with demo stories

All demo data can be replaced with your own content.

---

## 💾 Data Storage

All data is stored locally in your browser using **localStorage**:
- Your profile information
- All posts (images/videos as base64)
- Likes and saves
- Comments
- Stories you've seen

**Note:** Data is device-specific. Clearing browser cache will delete all data.

---

## 🛠 File Structure

```
instagram-clone.html
├── HTML Structure
│   ├── Top Navigation Bar
│   ├── Stories Bar
│   ├── Feed Page
│   ├── Search/Explore Page
│   ├── Profile Page
│   ├── Activity Page
│   └── Bottom Navigation
│
├── CSS Styling
│   ├── Global Styles
│   ├── Component Styles
│   └── Responsive Design
│
└── JavaScript
    ├── State Management (localStorage)
    ├── Rendering Functions
    ├── Event Handlers
    └── Utility Functions
```

---

## ⚙️ Customization

### Change Profile Info
Edit the `seedState()` function around line 294:
```javascript
profile:{
  username:"your.username",
  name:"Your Name",
  bio:"Your bio here",
  avatar:"image-url"
}
```

### Change Colors
Edit CSS variables at the top:
```css
:root{
  --bg:#fff;
  --text:#262626;
  --blue:#0095f6;
  --red:#ed4956;
}
```

### Add More Demo Users
Edit `demoStoryUsers` array around line 338

---

## 🐛 Known Limitations

- Videos are stored as base64 in localStorage (large files may hit size limits)
- No real-time sync across devices
- Comments and likes are local only
- No image compression (consider for production)
- No authentication (all data is public)

---

## 📱 Browser Support

- ✅ Chrome/Edge (Mobile & Desktop)
- ✅ Firefox (Mobile & Desktop)
- ✅ Safari (iOS & Mac)
- ✅ Samsung Internet

**Requires:** ES5+ JavaScript support

---

## 🚀 Production Tips

### For Larger Scale:
1. **Use a Backend** - Connect to a real database instead of localStorage
2. **Image Optimization** - Compress images before uploading
3. **Authentication** - Add user login system
4. **Real-time Sync** - Use WebSocket or real-time database
5. **Video Hosting** - Store videos on a CDN, not base64

### For Better Performance:
1. Limit video file sizes (localStorage limit ~5-10MB)
2. Compress images to reasonable dimensions
3. Cache static assets
4. Use service workers for offline support

---

## 📄 License

This project is free to use and modify. Created by **Rafiqat Ali, Kashmir**.

Feel free to:
- ✅ Use for personal projects
- ✅ Modify and customize
- ✅ Share with others
- ✅ Upload to GitHub
- ✅ Add to your portfolio

Just keep the creator attribution in the code! 🙏

---

## 🤝 Contributing

Found a bug or want to add a feature?

1. Test thoroughly on your device
2. Document any issues clearly
3. Share improvements via pull requests
4. Give credit to original creator

---

## 📧 Connect

- **Instagram:** [@rafiqat.khatana](https://instagram.com/rafiqat.khatana)
- **YouTube:** [Soulreaper8-v3c](https://youtube.com/@Soulreaper8-v3c)
- **Creator:** Rafiqat Ali, Kashmir

---

## 🎉 Enjoy!

This is a fully functional social media clone. Use it to learn, build, and share! Happy coding! 🚀

---

**Last Updated:** June 2026  
**Version:** 2.0 (Video Support Added)
