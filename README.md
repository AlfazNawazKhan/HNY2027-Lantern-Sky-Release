# 🏮 New Year 2027: Lantern Sky Release

A serene, interactive web experience where users can type their wishes for the upcoming year and watch them transform into glowing lanterns drifting into the night sky.

![Tech Stack](https://img.shields.io/badge/Tech-Vue3_+_Vanilla_CSS-orange)

## ✨ Features

- **Interactive Wish Making**: Type a wish and press Enter/Click to release a lantern.
- **Procedural Animation**: Each lantern has randomized speed, size, and horizontal position for a natural feel.
- **Persistent Counter**: Uses `localStorage` to remember the total number of wishes released across browser sessions.
- **Responsive Design**: Works seamlessly on mobile devices and desktops.
- **Zero Build Step**: Runs directly in the browser using Vue.js via CDN.

## 🚀 Getting Started

This project requires no installation or build tools.

1. Clone or download the repository.
2. Open `index.html` in any modern web browser.
3. Start making wishes!

## 🛠️ Technical Details

- **Framework**: Vue.js 3 (Global Build)
- **Styling**: Inline CSS with Keyframe Animations
- **State Management**: Vue Reactive Data + LocalStorage
- **Design Concept**: Dark mode aesthetic with radial gradients and CSS glow effects to simulate bioluminescent paper lanterns.

## 📝 Customization

- **Colors**: Modify the `.lantern` CSS class gradient to change lantern colors.
- **Speed**: Adjust `randomDuration` in the JavaScript section to make lanterns float faster or slower.
- **Background**: Replace the `.stars` CSS background with an image URL for a different sky effect.

## 📄 License

MIT License - Feel free to use this for your own New Year celebrations!
