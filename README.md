# A Sky We Share
Open this folder in VS Code, then run `npm install && npm start` in its terminal. Open http://localhost:3001. Do not use Live Server. Open two browser windows to test shared stars, connections and cursors.

## Deployment
Render: use this folder as root, build command `npm install && npm run build`, start command `node server.js`. Set CLIENT_ORIGIN to your GitHub Pages origin (or leave unset for public access). For GitHub Pages, set VITE_SERVER_URL to the HTTPS Render URL in a local .env.production file, then run `npm run deploy` after pushing to GitHub and configuring Pages to use the gh-pages branch.

## Design and state map
Visitors create stars containing wishes, explore wishes and connect stars from different visitors. The server owns stars, links and visitors. React mirrors these in useState; selected tool, draft, color and selected star are local. Socket listeners are registered in useEffect and removed with socket.off. The server generates IDs and rejects duplicate connections. Data is in memory and resets on restart.


Open index.html directly for an offline interactive preview. Preview data is local and temporary; real collaboration requires npm install and npm start. The React application replaces the preview when built and served.
