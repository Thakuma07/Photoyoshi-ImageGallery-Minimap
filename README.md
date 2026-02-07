# 🖼️ Photoyoshi: Image Gallery with Interactive Minimap

A premium, highly interactive image gallery featuring a smooth, responsive minimap for navigation. Built with performance and aesthetics in mind, Photoyoshi offers a seamless user experience for exploring visual content.

<img width="1920" height="1080" alt="Screenshot (245)" src="https://github.com/user-attachments/assets/6186e3ba-230b-4698-8500-8bf48b1c4e2c" />



## ✨ Features

- **🎮 Interactive Minimap**: A sidebar navigation tool that allows users to browse through images quickly.
- **🌊 Smooth Interpolation (Lerp)**: Utilizes linear interpolation for buttery-smooth scrolling and transitions between images.
- **📱 Fully Responsive**: Dynamic layout that adapts perfectly from desktop (vertical minimap) to mobile devices (horizontal minimap).
- **🎯 Precise Indicator**: An active image indicator in the minimap that syncs perfectly with the main preview.
- **🖱️ Multi-input Support**: Optimized for mouse wheel scrolling, touch gestures, and direct click navigation.
- **🧩 Web-Safe Typography**: Uses premium typography with fallback support for a consistent look.

---

## 🛠️ Technologies Used

- **HTML5**: Semantic structure for accessibility and SEO.
- **CSS3**: Modern layouts using Flexbox and Absolute positioning, with custom media queries for responsiveness.
- **Vanilla JavaScript**: Lightweight, performant logic for animations and event handling without external dependency bloat.

---

## 📂 Project Structure

```text
Photoyoshi/
├── assets/          # Project images and visual assets
├── fonts/           # Custom typography files
├── index.html       # Main entry point
├── styles.css       # Core design system and layout
└── script.js       # Gallery logic and animation engine
```

---

## 🚀 Getting Started

### Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/Thakuma07/Photoyoshi-ImageGallery-Minimap.git
    ```
2.  **Open the project**:
    Simply open the `index.html` file in your favorite web browser.

### Usage

-   **Scroll**: Use your mouse wheel or touch-swipe to navigate through the collection.
-   **Click**: Pick a specific image from the minimap to instantly jump to it.
-   **Explore**: Watch the main preview update dynamically as you move through the items.

---

## 📏 Design Specifications

### Desktop Layout
- **Minimap**: Located on the right side, oriented vertically.
- **Gallery**: Takes center stage with a large preview area.

### Mobile Layout
- **Minimap**: Automatically switches to a horizontal layout at the bottom of the screen.
- **Touch-Friendly**: Increased hit areas and touch-optimized scroll velocity.

---

## 👨‍💻 Developed By

Built with ❤️ by **Thakuma.dev**

---

> [!TIP]
> To add more images, simply append a new `.item` div in `index.html` and update the gallery logic if necessary.

> [!IMPORTANT]
> Ensure images are placed in the `/assets` directory for the relative paths to work correctly.
