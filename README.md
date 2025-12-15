# Kinetic Void - Gesture-Controlled 3D Particle System

A mesmerizing interactive web application that transforms hand gestures into dynamic 3D particle animations. Control complex geometric shapes and visual patterns through intuitive hand tracking using your device's camera.

## Features

- **Gesture-Based Control**: Use hand gestures to morpho between 9 different 3D particle shapes
- **Real-Time Hand Tracking**: MediaPipe-powered hand detection and position tracking
- **Smooth Particle Animations**: 30,000 particles morphing smoothly between shapes
- **Interactive Visualization**: Watch particles transform with fluid animations and color transitions
- **Fullscreen Support**: Immersive viewing with fullscreen mode support (Press F or click button)
- **Live Camera Preview**: Built-in camera feed preview to see your hand gestures

## Hand Gestures & Shapes

| Gesture | Fingers Up | Shape | Symbol |
|---------|-----------|-------|--------|
| Fist | 0 | Black Hole | ⚫ |
| Thumb | 1 | Sphere | 🔮 |
| Peace | 2 | DNA Helix | 🧬 |
| Three | 3 | Pyramid | ⚠️ |
| Four | 4 | Torus | 🍩 |
| Open Hand | 5 | Galaxy | 🌌 |
| Thumb + Index | L-Shape | Atom | ⚛️ |
| Shaka (Thumb + Pinky) | - | Hourglass | ⏳ |
| Rock (Index + Pinky) | - | Heart | ❤️ |

## How It Works

1. **Camera Access**: The application requests access to your device's camera
2. **Hand Detection**: MediaPipe hand detection runs in real-time to identify hand landmarks
3. **Gesture Recognition**: Analyzes finger positions to determine which gesture you're making
4. **Position Tracking**: Tracks the position of your middle finger (landmark 8) to move the particle system
5. **Particle Morphing**: Smoothly animates particles from one shape configuration to another
6. **Visual Feedback**: Dynamic colors and responsive animations based on your gestures

## Technologies Used

- **Three.js**: 3D graphics rendering and particle system
- **MediaPipe**: Hand detection and gesture recognition
- **WebGL**: Hardware-accelerated graphics rendering
- **HTML5 Canvas**: Video and graphics display
- **JavaScript (ES6)**: Core application logic

## Getting Started

### Requirements
- A modern web browser with WebGL support
- Webcam/camera access
- HTTPS connection (or localhost for development)

### Installation & Running

1. Clone the repository:
```bash
git clone https://github.com/hsrshithrx/KineticVoid-gesture-controlled-3D-particle-system.git
cd KineticVoid
```

2. Open `particle.html` directly in your browser or serve it locally:
```bash
# Using Python 3
python -m http.server 8000

# Or using Node.js http-server
npx http-server
```

3. Navigate to `http://localhost:8000/particle.html` in your browser

4. **Grant camera permissions** when prompted

5. **Start gesturing** with your hand in front of the camera!

## Configuration

You can customize the particle system by modifying these constants in the script:

```javascript
const PARTICLE_COUNT = 30000;    // Number of particles (affects performance)
const PARTICLE_SIZE = 0.15;      // Size of each particle
const MORPH_SPEED = 0.08;        // Speed of shape morphing (0-1)
```

## UI Controls

- **Hand Position**: Move your hand to control the particle system's position
- **Fullscreen Button (⛶)**: Toggle fullscreen mode
- **F Key**: Keyboard shortcut for fullscreen
- **Camera Preview**: Bottom-right corner shows your webcam feed (mirrored)
- **Live Stats**: Top-left displays current shape, finger count, and gesture guide

## Performance Tips

- Reduce `PARTICLE_COUNT` if experiencing performance issues
- Lower `PARTICLE_SIZE` for better performance
- Ensure good lighting for optimal hand detection
- Close unnecessary browser tabs and applications

## Browser Support

- Chrome/Edge 79+
- Firefox 78+
- Safari 14.1+
- Mobile browsers (iOS Safari 14.5+, Chrome Android)

## Troubleshooting

**Camera not working?**
- Check browser permissions for camera access
- Ensure HTTPS or localhost connection
- Try a different browser

**Hand not detected?**
- Improve lighting conditions
- Position hand fully in frame
- Keep hand at arm's length distance

**Poor performance?**
- Reduce `PARTICLE_COUNT` value
- Check system resources
- Close other applications

## Credits

- Built with [Three.js](https://threejs.org/)
- Hand detection powered by [MediaPipe](https://mediapipe.dev/)
- Camera utilities from MediaPipe

## License

This project is open source and available under the MIT License.

## Author

Created by [hsrshithrx](https://github.com/hsrshithrx)

---

**Enjoy creating kinetic voids with your gestures!** 🌌✨
