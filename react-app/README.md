# React + Vite App

A modern React application built with Vite, featuring fast HMR (Hot Module Replacement), ESLint configuration, and optimized build performance.

## Installation

1. Clone or download this repository
2. Install dependencies:

```bash
npm install
```

## Getting Started

### Development Server

Start the development server with hot module replacement:

```bash
npm run dev
```

The app will be available at `http://localhost:5173` (or the next available port).

### Build for Production

Create an optimized production build:

```bash
npm run build
```

### Preview Production Build

Preview the production build locally:

```bash
npm run preview
```

### Lint Code

Check for code quality issues:

```bash
npm run lint
```

## Project Structure

```
react-app/
├── public/              # Static assets
├── src/
│   ├── assets/         # Images, fonts, and other assets
│   ├── App.jsx         # Main component
│   ├── main.jsx        # Application entry point
│   └── index.css       # Global styles
├── index.html          # HTML entry point
├── package.json        # Dependencies and scripts
├── vite.config.js      # Vite configuration
└── eslint.config.js    # ESLint configuration
```

## Available Plugins

This template uses one of the following official Vite React plugins:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## Features

- ⚡ **Fast Refresh** - Instant feedback on code changes
- 🔍 **ESLint** - Code quality and styling standards
- 📦 **Optimized Builds** - Vite's fast and efficient bundling
- 🎨 **Modular CSS** - Flexible styling approach

## React Compiler

The React Compiler is not enabled by default due to its impact on dev & build performance. To enable it, see the [React Compiler documentation](https://react.dev/learn/react-compiler/installation).

## ESLint Configuration

For production applications, we recommend using TypeScript with type-aware lint rules. Check out the [TypeScript template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io).

## Learn More

- [Vite Documentation](https://vitejs.dev)
- [React Documentation](https://react.dev)
- [ESLint Documentation](https://eslint.org)
