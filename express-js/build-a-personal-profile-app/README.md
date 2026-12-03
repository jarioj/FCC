# Build a Personal Profile App

A small Express.js project from freeCodeCamp's Back End Development and APIs certification. It's a basic web server that serves a homepage, a couple of text routes, and a JSON profile for "Camper Bot."

## What's in here

- `index.js`: the Express server with all the routes
- `package.json`: project info, dependencies, and the `start` script
- `package-lock.json`: locks the exact versions of the installed packages

## Routes

| Route | Response |
| --- | --- |
| `/` | Welcome message for Camper Bot's homepage |
| `/hobbies` | A sentence about cycling, boating, and guitar |
| `/skills` | A sentence listing JavaScript, Node.js, and Express.js |
| `/api/profile` | JSON with `name`, `hobbies`, and `skills` |

## Running it

1. Install the dependencies:

   ```bash
   npm install

    Start the server:
    bash

    npm start

    Open http://localhost:3000 in your browser, or try /api/profile to see the JSON.

To stop the server, press Ctrl+C.


Built with

    Node.js
    Express.js
