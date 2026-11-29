<p align="center"><img src="docs/assets/banner.png" alt="React Small Apps: A React Router starter project meant to hold small apps" width="880"></p>

<p align="center"><strong>A React Router starter project meant to hold small apps</strong></p>

<p align="center"><a href="https://github.com/conao3/react-small-apps/stargazers"><img src="https://img.shields.io/github/stars/conao3/react-small-apps?style=flat" alt="GitHub stars"></a></p>

<p align="center"><a href="#getting-started">Getting Started</a> | <a href="#deployment">Deployment</a> | <a href="#project-structure">Project Structure</a> | <a href="#license">License</a></p>

<h1>React Small Apps</h1>

A collection of small React applications built with [React Router](https://reactrouter.com), a full-stack web framework that leverages React for building fast, modern web experiences.

## Overview

This project demonstrates React Router patterns and React best practices through concise, focused examples. It is configured for seamless deployment to [Vercel](https://vercel.com) with zero configuration.

## Tech Stack

- **Framework:** React Router 8
- **UI Library:** React 19
- **Language:** TypeScript
- **Deployment:** Vercel
- **Analytics:** Vercel Analytics

## Getting Started

### Prerequisites

- Node.js 24 or higher
- pnpm 12.21.0

### Installation

```sh
pnpm install
```

### Development

Start the development server:

```sh
pnpm dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

<img src="images/index.png" width="837" alt="Index page with a heading and three tutorial and documentation links">

The screenshot shows the index page served by the development server, which contains only static sample content.

### Production Build

```sh
pnpm build
```

## Deployment

### Deploy to Vercel

The easiest way to deploy is with Vercel:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/vercel/vercel/tree/main/examples/react-router&template=react-router)

Alternatively, deploy using the [Vercel CLI](https://vercel.com/cli):

```sh
pnpm dlx vercel
vercel
```

## Project Structure

```
app/
  routes.ts          # Route configuration
  entry.client.tsx   # Client-side entry point
  entry.server.tsx   # Server-side entry point
  root.tsx           # Root component
  routes/            # Route components
public/              # Static assets
```

## License

MIT
