# Wildy Riftian Hover Effect

An interactive folder gallery component with sophisticated hover animations built with vanilla JavaScript and GSAP.

## 🎯 Overview

This application showcases an animated folder interface with advanced hover effects. It features a grid of 6 interactive folders, each with unique preview images that animate on hover, creating an engaging user experience.

## ✨ Features

- **Interactive Folder Grid**: 6 folders with unique identifiers and thematic names
- **Advanced Hover Animations**: GSAP-powered smooth transitions with staggered timing
- **Image Preview System**: Each folder displays 3 preview images that rotate and move on hover
- **Responsive Design**: Mobile-first approach with stacked layout on smaller screens
- **Disabled State Management**: Other folders fade out when one is hovered
- **Dynamic Breakpoint Detection**: Automatic animation toggling based on screen size

## 🎨 Design

### Color Palette
- Background: `#f4f7f0` (Light beige)
- Text: `#0f0f0f` (Dark gray)
- Variant 1: `#ffc640` (Yellow)
- Variant 2: `#d5d9d2` (Light gray)
- Variant 3: `#b0b3ad` (Medium gray)

### Typography
- **Headings**: DM Sans (400 weight)
- **Labels**: DM Mono (500 weight, uppercase)

### Layout
- Folders arranged in 3 rows with different flex ratios
- Negative bottom margins for layered effect
- Responsive stacking on mobile devices

## 🛠️ Technical Stack

- **JavaScript**: Vanilla ES6+ with modules
- **Animations**: GSAP 3.13.0
- **Build Tool**: Vite 7.1.7
- **Styling**: Pure CSS with custom properties
- **Fonts**: Google Fonts (DM Sans, DM Mono)

## 📁 Project Structure

```
component-41/
├── index.html          # Main HTML file
├── script.js           # JavaScript logic and animations
├── styles.css          # CSS styles and responsive design
├── package.json        # Dependencies and scripts
├── public/             # Static assets
│   ├── img-1.jpg       # Preview images (1-18)
│   ├── img-2.jpg
│   └── ...
└── README.md           # This file
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone or download the project**
   ```bash
   cd component-41
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   - Navigate to the URL provided by Vite (typically `http://localhost:5173`)

## 📱 Responsive Behavior

### Desktop (>1000px)
- Full animation system enabled
- Hover effects with image rotations
- Layered folder positioning
- Smooth transitions

### Mobile (≤1000px)
- Animations disabled for performance
- Stacked vertical layout
- Simplified interaction
- Optimized touch experience

## 🎭 Folder Content

The application features 6 themed folders:

1. **01 - figures** (Variant 1 - Yellow)
2. **02 - persona** (Variant 2 - Light gray)
3. **03 - form** (Variant 2 - Light gray)
4. **04 - chromatic** (Variant 3 - Medium gray)
5. **05 - mythos** (Variant 1 - Yellow)
6. **06 - kinetics** (Variant 2 - Light gray)

## ⚡ Animation Details

### Hover Enter
- Folder wrapper moves up (`y: 0`)
- Images rotate with random angles (-20° to 20°)
- Images slide up (`y: "-100%"`)
- Staggered timing (25ms delays)

### Hover Leave
- Reverse animations with different easing
- Images return to original positions
- Folder wrapper returns to initial state

### Performance Optimizations
- `will-change: transform` for smooth animations
- Efficient event handling
- Mobile detection to disable animations

## 🎨 Customization

### Adding New Folders
1. Add HTML structure in `index.html`
2. Include preview images in `public/` folder
3. Update CSS for new variants if needed
4. JavaScript will automatically handle new folders

### Modifying Colors
Update CSS custom properties in `:root`:
```css
:root {
  --variant-1: #your-color;
  --variant-2: #your-color;
  --variant-3: #your-color;
}
```

### Animation Timing
Modify GSAP animation parameters in `script.js`:
```javascript
gsap.to(element, {
  duration: 0.25,        // Animation duration
  ease: "back.out(1.7)", // Easing function
  delay: 0.025           // Stagger delay
});
```

## 🔧 Development

### Available Scripts
- `npm run dev` - Start development server with hot reload

### Browser Support
- Modern browsers with ES6+ support
- CSS Grid and Flexbox support required
- GSAP animations require modern browser

## 📄 License

ISC License

## 🤝 Contributing

This is a design component showcase. Feel free to:
- Fork for your own projects
- Submit issues for bugs
- Suggest improvements

## 🎯 Use Cases

Perfect for:
- Creative agency websites
- Design portfolio sections
- Interactive galleries
- UI/UX demonstration projects
- Component libraries

---

**Design Ledger - Experiment 0492**
