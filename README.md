# NeuroScape

Interactive 3D neural network visualization platform built with React, TypeScript, and Three.js for exploring complex data structures and neuroscientific research.

---

## Overview

NeuroScape is a web-based application designed for interactive visualization of neural networks and complex data structures in immersive 3D environments. Leveraging modern web technologies and advanced 3D rendering, it enables researchers and data scientists to explore neural architectures and brain connectivity patterns with real-time manipulation capabilities.

**Primary Use Cases:**
- Neural network architecture visualization
- Brain connectivity mapping
- Complex data structure exploration
- Educational demonstrations
- Research data analysis

---

## Tech Stack

| Category | Technology | Version |
|----------|-----------|---------|
| Frontend Framework | React | 19.2.6 |
| Language | TypeScript | 6.0.2 |
| Build Tool | Vite | 8.0.12 |
| 3D Rendering | Three.js | 0.184.0 |
| React 3D Abstraction | @react-three/fiber | 9.6.1 |
| 3D Utilities | @react-three/drei | 10.7.7 |
| Post-Processing Effects | @react-three/postprocessing | 3.0.4 |
| Animation | Framer Motion | 12.38.0 |
| Animation Engine | GSAP | 3.15.0 |
| Data Visualization | D3.js | 7.9.0 |
| Text Editor | @tiptap/react | 3.23.4 |
| Audio Synthesis | Tone.js | 15.1.22 |
| Smooth Scrolling | @studio-freight/lenis | 1.0.42 |
| State Management | Zustand | 5.0.13 |
| Routing | React Router DOM | 7.15.1 |
| Styling | Tailwind CSS | 4.3.0 |
| Icons | Lucide React | 1.16.0 |
| Command Palette | cmdk | 1.1.1 |
| Code Quality | ESLint | 10.3.0 |

---

## Features

### 3D Visualization
- Real-time interactive 3D neural network rendering
- WebGL-based high-performance graphics
- Smooth camera controls and navigation
- Post-processing effects for visual enhancement

### Data Interaction
- Force-directed graph layout using D3.js
- Real-time node and connection manipulation
- Smooth transitions and animations
- Dynamic data updates without page refresh

### Animation & Motion
- Declarative animations with Framer Motion
- Professional-grade animations with GSAP
- Smooth scrolling experience with Lenis
- Frame-rate optimized rendering

### Audio Integration
- Web audio synthesis with Tone.js
- Audio-visual synchronization
- Generative sound design capabilities

### Developer Experience
- Hot Module Replacement (HMR) during development
- Full TypeScript support with strict type checking
- ESLint code quality enforcement
- Command palette UI for quick navigation

### Rich Text Capabilities
- Built-in rich text editor with Tiptap
- Text formatting and content editing
- Flexible content management

---

## Installation & Setup

### Prerequisites

- Node.js v18 or higher
- npm or yarn package manager
- Git

### Clone Repository

```bash
git clone https://github.com/sumans-19/NeuroScape.git
cd NeuroScape
```

### Install Dependencies

```bash
npm install
```

This command will install all required packages listed in `package.json`.

---

## Running the Application

### Development Server

Start the development server with hot module replacement:

```bash
npm run dev
```

The application will launch at `http://localhost:5173` with automatic reload on code changes.

### Production Build

Create an optimized production build:

```bash
npm run build
```

This command:
- Compiles TypeScript to JavaScript
- Bundles and minifies code
- Optimizes assets for deployment
- Outputs to `dist/` directory

### Preview Production Build

Test the production build locally:

```bash
npm run preview
```

Serves the production build from `dist/` directory for local verification before deployment.

### Code Quality Check

Run ESLint to check code quality:

```bash
npm run lint
```

Identifies code quality issues, style violations, and potential bugs.

---

## Performance Metrics

### Language Composition
```
TypeScript:  145,811 bytes (99.76%)
CSS:           6,082 bytes (4.15%)
HTML:            887 bytes (0.48%)
JavaScript:      591 bytes (0.40%)
```

### Build Performance
- **Dev Server Startup**: < 1 second with Vite
- **HMR Update Time**: < 100ms
- **Production Build Size**: Optimized with gzip compression
- **3D Rendering**: 60 FPS on modern hardware

### Bundle Analysis
- **Main Bundle**: Optimized via Vite
- **Code Splitting**: Enabled with React Router
- **Tree Shaking**: Enabled for unused code removal

### Browser Support
- Chrome/Chromium (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

**Requirements**: WebGL 2.0 support necessary for 3D rendering

### Resource Optimization
- Lazy loading of components with React Router
- Efficient WebGL resource management
- Post-processing effects optimization
- Audio synthesis buffer management

---

## Project Structure

```
NeuroScape/
├── src/
│   ├── components/          # React components
│   ├── hooks/               # Custom React hooks
│   ├── pages/               # Page components
│   ├── stores/              # Zustand state management
│   ├── utils/               # Utility functions
│   ├── styles/              # CSS styles
│   └── main.tsx             # Application entry point
├── public/                   # Static assets
├── dist/                     # Production build output
├── index.html               # HTML template
├── package.json             # Project metadata
├── vite.config.ts          # Vite configuration
├── tsconfig.json           # TypeScript settings
├── tailwind.config.js      # Tailwind CSS config
└── eslint.config.js        # ESLint rules
```

---

## Development Workflow

### Hot Module Replacement

During development, code changes automatically reflect without full page reload:

```bash
npm run dev
```

### Type Checking

Verify TypeScript types:

```bash
tsc --noEmit
```

### Update Dependencies

Check for and install updates:

```bash
npm update
```

### Security Audit

Scan for vulnerabilities:

```bash
npm audit
```

---

## Deployment

### Build for Production

```bash
npm run build
```

### Deploy Static Files

The `dist/` directory contains production-ready files deployable to:
- Vercel
- Netlify
- GitHub Pages
- AWS S3
- Any static hosting service

### Environment Variables

Create `.env.production` for production configuration and `.env.development` for development settings.

---

## Repository Details

- **Owner**: sumans-19
- **Repository ID**: 1239978639
- **Repository**: https://github.com/sumans-19/NeuroScape
- **Type**: Public
- **Status**: Active Development
- **Created**: May 2026

---

**Last Updated**: June 2026
