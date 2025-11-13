# coss ui Landing Page

A beautiful, responsive landing page for [coss.com](https://coss.com) - showcasing a collection of beautifully designed, accessible, and composable React components.

## Features

- 🎨 Modern, clean design with Tailwind CSS
- ♿ Accessibility-first approach
- 📱 Fully responsive across all devices
- ⚡ Built with Vite for fast development
- 🎯 Component showcase sections
- 💅 Gradient backgrounds and glass-morphism effects
- 🌙 Dark mode ready

## Tech Stack

- **React 18** - UI library
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Base UI** - Foundational component logic

## Getting Started

### Prerequisites

- Node.js 18+ and npm/pnpm/yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd coss
```

2. Install dependencies:
```bash
npm install
# or
pnpm install
# or
yarn install
```

### Development

Start the development server:

```bash
npm run dev
```

The site will be available at `http://localhost:3000`

### Build

Create a production build:

```bash
npm run build
```

### Preview

Preview the production build locally:

```bash
npm run preview
```

## Project Structure

```
coss/
├── src/
│   ├── components/
│   │   └── LandingPage.jsx    # Main landing page component
│   ├── App.jsx                 # Root app component
│   ├── main.jsx               # Application entry point
│   └── index.css              # Global styles with Tailwind
├── index.html                 # HTML template
├── vite.config.js             # Vite configuration
├── tailwind.config.js         # Tailwind CSS configuration
├── postcss.config.js          # PostCSS configuration
└── package.json               # Project dependencies
```

## Customization

### Colors

Edit `tailwind.config.js` to customize the color palette:

```js
theme: {
  extend: {
    colors: {
      primary: {
        // Your custom colors
      },
    },
  },
}
```

### Components

All components are in `src/components/`. Edit `LandingPage.jsx` to customize:
- Hero section
- Features
- Component showcase
- Call-to-action sections

## Design Philosophy

Built following the coss ui design principles:
- **Copy & Paste**: Own your code, no black boxes
- **Accessible**: WCAG compliant components
- **Composable**: Mix and match to create unique interfaces
- **Customizable**: Full control over styling and behavior

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
