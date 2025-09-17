# InfoStream News Web App

InfoStream is a React-based news aggregator web application that fetches and displays top headlines from various categories using the NewsAPI. It features infinite scrolling, category navigation, and a loading bar for improved user experience.

## Features
- Browse news by categories: Business, Entertainment, General, Health, Science, Sports, Technology
- Infinite scroll for seamless news loading
- Responsive navigation bar
- Loading bar indicator for API requests
- Modern UI built with React

## Getting Started

### Prerequisites
- Node.js and npm installed
- NewsAPI key (get one from https://newsapi.org/)

### Installation
1. Clone the repository or download the source code.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the root directory and add your NewsAPI key:
   ```env
   REACT_APP_NEWS_API=your_api_key_here
   ```
4. Start the development server:
   ```bash
   npm start
   ```
   The app will run at [http://localhost:3000](http://localhost:3000).

## Project Structure
```
newsapp/
├── public/
├── src/
│   ├── components/
│   │   ├── Nav.js
│   │   ├── News.js
│   │   ├── NewsItem.js
│   │   └── spinner.js
│   ├── App.js
│   └── ...
├── package.json
└── README.md
```

## Scripts
- `npm start` — Run the app in development mode
- `npm test` — Launch the test runner
- `npm run build` — Build the app for production
- `npm run eject` — Eject configuration (advanced)

## Dependencies
- React
- React Router DOM
- React Infinite Scroll Component
- React Top Loading Bar
- NewsAPI

## License
This project is for educational/demo purposes.
