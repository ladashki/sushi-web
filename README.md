# Hello Node + React (Vite)

This is a minimal "Hello World" workspace with a Node.js Express server and a Vite + React client.

Quick steps (PowerShell):

1. Install server dependencies

```powershell
cd server; npm install
```

2. Install client dependencies

```powershell
cd client; npm install
```

3. Run the server (in one terminal)

```powershell
cd server; npm run start
```

4. Run the client (in another terminal)

```powershell
cd client; npm run dev
```

Visit http://localhost:5173 to see the React app. The app fetches `/api/hello` which is proxied to the server running on port 3001.

If you want to run both at once, open two PowerShell windows and run the server and client commands in parallel. Alternatively you can install `concurrently` globally or as a dev-dependency and create a root-level script to run both.
