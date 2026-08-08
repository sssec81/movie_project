# Movie App

A simple movie-browsing interface built with React and Vite. The app displays a responsive grid of sample movies, supports title-based filtering, and includes navigation between the home and favorites pages.

## Features

- Browse movie cards in a responsive grid
- Filter movies by title
- Navigate between Home and Favorites without a page reload
- Responsive styling for desktop and mobile screens
- Favorites page empty state

> The movie data and favorite button currently use placeholder behavior. Connecting a movie API and saving favorites are planned improvements.

## Tech Stack

- React 19
- React Router
- Vite
- CSS
- ESLint

## Getting Started

### Prerequisites

Install [Node.js](https://nodejs.org/) and npm.

### Installation

```bash
git clone git@github.com:sssec81/movie_project.git
cd movie_project
npm install
```

### Run locally

```bash
npm run dev
```

Open the local URL shown by Vite in your browser.

## Available Scripts

```bash
npm run dev      # Start the development server
npm run build    # Create a production build
npm run preview  # Preview the production build
npm run lint     # Check the code with ESLint
```

## Project Structure

```text
movie_project/
├── public/               # Static assets
├── src/
│   ├── components/       # Navbar and movie card components
│   ├── css/              # Component and page styles
│   ├── pages/            # Home and Favorites pages
│   ├── App.jsx           # Routes and main layout
│   └── main.jsx          # Application entry point
├── index.html
└── package.json
```

## Possible Improvements

- Load real movie data from an API
- Display movie poster images
- Add and remove favorite movies
- Save favorites in local storage
- Show a message when a search has no results

## Repository

[github.com/sssec81/movie_project](https://github.com/sssec81/movie_project)
