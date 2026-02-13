# SPLITX - Generative Vector Art Tool

A versatile web-based tool for creating generative graphics and animations, designed to transform built-in vector shapes or custom SVG graphics into dynamic compositions.

## Features

- **Vector Shape Manipulation**: Duplicate, offset, scale, and rotate shapes
- **Built-in Shapes**: Circle, Square, Triangle, Hexagon, Star, Heart, Cross, Diamond
- **Custom SVG Support**: Drag and drop your own SVG files onto the canvas
- **Animation Modes**: Noise, Sine, Cosine, and Combined animation algorithms
- **Canvas Splitting**: Mirror content horizontally, vertically, or in four sections
- **Gradient & Hue Shift**: Dynamic color transitions
- **Export Options**: PNG, JPG, SVG, and WebM video
- **Preset System**: Save and load settings as JSON files

## Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Controls

### Mouse / Touchpad
- **Hold Click + Move**: Move shape position
- **Hold Click + Move + Shift**: Adjust shape transition
- **Scroll + Shift**: Adjust canvas scaling
- **Scroll + Ctrl/Cmd**: Rotate shape

### Keyboard Shortcuts
- **Space**: Toggle animation play/pause
- **Shift + R**: Randomize settings

## Architecture

This tool follows the architecture pattern from similar generative art tools:

- **p5.js**: Canvas management and rendering loop
- **Paper.js**: Vector graphics and SVG handling
- **Tweakpane**: UI controls and parameter panel
- **Simplex Noise**: Procedural animation
- **Vite**: Build tool and dev server

### Project Structure

```
src/
├── main.js      # Main p5.js sketch and rendering engine
├── state.js     # Central state store for all parameters
├── ui.js        # Tweakpane UI setup
├── presets.js   # Built-in presets and preset management
└── media.js     # SVG drag-drop and file import handling
```

## Presets

Built-in presets include:
- **Hypnotic Rings**: Concentric animated circles with four-way mirror
- **Noise Swarm**: Chaotic hexagonal pattern with noise animation
- **Kaleidoscope**: Geometric triangle pattern with rotation
- **Vertical Mirror**: Tall diamond pattern with vertical split
- **Horizontal Wave**: Wide star pattern with wave animation
- **Minimal Static**: Simple static composition
- **Organic Flow**: Dense organic pattern with heavy noise
- **Geometric Precision**: Clean hexagonal pattern

## SVG Import

Drop any SVG file onto the canvas to use it as a custom shape. The tool supports:
- Path elements
- Polygon/Polyline elements
- Circle elements
- Rectangle elements

## Export

- **Image**: PNG or JPG at current or scaled resolution
- **SVG**: Scalable vector output
- **Video**: WebM format with adjustable FPS and duration

## License

This is a recreation of the SPLITX tool for educational purposes.

## Credits

Built with:
- [p5.js](https://p5js.org/) - Creative coding library
- [Paper.js](http://paperjs.org/) - Vector graphics scripting
- [Tweakpane](https://tweakpane.github.io/) - UI pane library
- [Simplex Noise](https://github.com/joshforisha/open-simplex-noise-js) - Noise algorithm
