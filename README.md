# Candles Website

A Next.js application for a candles website built with TypeScript, Tailwind CSS, and Radix UI components.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- **Node.js** (version 18 or higher recommended)
- **npm** (comes with Node.js) or **yarn** or **pnpm**

You can check if you have Node.js installed by running:
```bash
node --version
npm --version
```

## Getting Started

### 1. Install Dependencies

Navigate to the `candle-app` directory and install the project dependencies:

```bash
cd candle-app
npm install
```

### 2. Run the Development Server

Start the development server:

```bash
npm run dev
```

The application will be available at [http://localhost:3000](http://localhost:3000).

Open your browser and navigate to this URL to view the application. The page will automatically reload when you make changes to the code.

### 3. Build for Production

To create an optimized production build:

```bash
npm run build
```

### 4. Start Production Server

After building, you can start the production server:

```bash
npm start
```

The production server will also be available at [http://localhost:3000](http://localhost:3000).

## Available Scripts

- `npm run dev` - Starts the development server
- `npm run build` - Creates an optimized production build
- `npm start` - Starts the production server (requires `npm run build` first)
- `npm run lint` - Runs ESLint to check for code issues

## Project Structure

The main application code is located in the `candle-app` directory:

- `app/` - Next.js App Router pages and layouts
- `components/` - React components and UI elements
- `lib/` - Utility functions
- `public/` - Static assets (images, icons, etc.)

## Technologies Used

- **Next.js 16** - React framework
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS framework
- **Radix UI** - Accessible component primitives
- **React 19** - UI library

## Troubleshooting

If you encounter any issues:

1. Make sure you're in the `candle-app` directory when running commands
2. Delete `node_modules` and `package-lock.json`, then run `npm install` again
3. Check that your Node.js version is compatible (18+ recommended)

