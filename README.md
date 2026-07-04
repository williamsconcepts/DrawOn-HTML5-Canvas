# DrawOn - HTML5 Canvas Drawing Board

A creative and interactive drawing application built with HTML5 Canvas that features dynamic hue-based color strokes.

## 🎨 Features

- **Full-Screen Canvas**: Drawing surface spans your entire browser window
- **Dynamic Hue Colors**: Stroke colors automatically cycle through the entire color spectrum (0-360°) as you draw
- **Smooth Drawing**: Rounded line joins and caps for smooth, natural-looking strokes
- **Real-time Rendering**: Instant visual feedback as you draw
- **Responsive**: Automatically adapts to window dimensions
- **Local Storage Persistence**: Your drawings are automatically saved and restored even after page refresh
- **Clear Canvas Button**: Quick button to clear all drawings and start fresh

## 🚀 How to Use

1. **Open the Application**
   - Simply open `index.html` in your web browser

2. **Start Drawing**
   - Click and drag your mouse across the canvas to draw
   - Release the mouse button to stop drawing

3. **Color Changes**
   - The stroke color automatically changes with each brush stroke
   - Colors cycle through the full HSL spectrum (red → orange → yellow → green → cyan → blue → purple → back to red)
   - Hue increments by 1° with each drawing operation for smooth color transitions

4. **Save Your Drawing**
   - Drawings are **automatically saved** to your browser's local storage
   - Your artwork will persist even if you close the browser or refresh the page

5. **Clear Your Drawing**
   - Click the **"Clear Canvas"** button in the top-right corner to erase all drawings
   - This will also remove the saved drawing from local storage

## 📋 Technical Details

### How the Hue Color Stroke Works

The application uses HSL (Hue, Saturation, Lightness) color format:

```javascript
ctx.strokeStyle = `hsl(${hue}, 100%, 50%)`;
hue++;
if (hue >= 360) {
  hue = 0;
}
```

- **Hue**: Cycles from 0° to 360° (full color spectrum)
- **Saturation**: Fixed at 100% (fully saturated colors)
- **Lightness**: Fixed at 50% (medium brightness)
- **Reset**: Automatically resets to 0° after reaching 360°

### Local Storage Persistence

Drawings are automatically persisted using the browser's `localStorage` API:

```javascript
// Save drawing to localStorage
function saveDrawing() {
  const dataURL = canvas.toDataURL('image/png');
  localStorage.setItem('canvasDrawing', dataURL);
}

// Load drawing from localStorage
function loadDrawing() {
  const savedDrawing = localStorage.getItem('canvasDrawing');
  if (savedDrawing) {
    const img = new Image();
    img.onload = function() {
      ctx.drawImage(img, 0, 0);
    };
    img.src = savedDrawing;
  }
}
```

- Drawings are saved as PNG data URLs in `localStorage`
- Automatically loads on page refresh or browser restart
- Each new drawing overwrites the previous one in storage
- Use the "Clear Canvas" button to remove saved drawings

| Setting | Value | Purpose |
|---------|-------|---------|
| `lineJoin` | round | Creates smooth corners between line segments |
| `lineCap` | round | Rounds the ends of lines |
| `lineWidth` | 5 | Stroke thickness |

### Event Listeners

- **mousedown**: Initiates drawing and captures starting position
- **mousemove**: Draws lines while mouse is held down
- **mouseup**: Stops drawing
- **mouseout**: Stops drawing when mouse leaves canvas

## 🔧 Browser Compatibility

Works in all modern browsers that support:
- HTML5 Canvas API
- Mouse events
- ES6 JavaScript (arrow functions, template literals)

**Tested on:**
- Chrome/Chromium
- Firefox
- Safari
- Edge

## 📁 File Structure

```
DrawOn-HTML5-Canvas/
├── index.html          # Main drawing application (finished version)
├── index-START.html    # Starter version with variable line width
└── README.md          # This file
```

## 🎯 Customization

You can easily modify the drawing behavior by adjusting these values in `index.html`:

```javascript
ctx.lineWidth = 5;           // Change stroke thickness
ctx.lineJoin = "round";      // Options: round, bevel, miter
ctx.lineCap = 'round';       // Options: round, butt, square
```

## 💡 Tips

- For a more artistic effect, try modifying the `lineWidth` to create varying stroke sizes
- Experiment with different `lineJoin` and `lineCap` settings for different aesthetics
- You can uncomment the `globalCompositeOperation` line for blend mode effects

## 📝 Notes

- The application uses the full window as the canvas for maximum drawing space
- Drawings are automatically saved to local storage and persist across sessions
- Each drawing session overwrites the previous drawing
- No authentication or cloud sync is required—all storage is local to your browser

---

**Created with HTML5 Canvas API** 🔥
