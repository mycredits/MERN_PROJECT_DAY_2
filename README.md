# Day 2: Class message board

A standalone classroom exercise. No login, accounts, student records or earlier files.
Open START_HERE.txt for the two-terminal Windows instructions. Use only invented text.
The board shows the newest ten records; older messages remain in the database.

## What is provided?
- backend/server.js: Express routes, CORS, database connection and result codes.
- backend/message.js: checks the type and cleans up whitespace.
- backend/.env.example: local example. Copy it once to backend/.env in Command Prompt.
- frontend/src/App.jsx: input, Post button, and list. main.jsx starts React. style.css styles the page.
- Each app has its own package.json and package-lock.json. npm ci installs its node_modules.
- The top-level package.json supplies two hosting commands. Do not run npm ci in this top folder.
- .gitignore excludes private settings, installed packages, logs and generated builds.
- postman/Day2.postman_collection.json: nine test requests, including deliberate mistakes.
- MongoDB uses day2_board.messages. The application and MongoDB create the collection as needed.
  To inspect it, connect Compass to mongodb://127.0.0.1:27017 and refresh after posting.

## Lab: inspect a message
1. Post Hello class in the browser. F12 > Network > Fetch/XHR > messages > Payload shows your text.
   Inspect the POST response (201). Refresh. GET /api/messages should return a list with your message.
2. Open backend/message.js. trim removes outer spaces. replace collapses whitespace to one space.
   In backend/server.js, the server rejects missing, blank, non-string or overlong text after cleanup.
   The limit is 80 UTF-16 code units; use English letters in the length exercise.
   React displays each string as text. Whitespace cleanup is not an HTML sanitizer.
3. Open backend/.env. MONGO_URI selects the database; PORT sets the API port;
   CLIENT_ORIGIN names the exact allowed browser origin. For testing only, change the origin from
   http://localhost:5173 to http://localhost:5174. Save. Stop only Terminal 1 (Ctrl+C), then run
   npm start in backend. Refresh http://localhost:5173/ and inspect F12 > Console.
   The browser blocks the page from reading the reply. Postman Desktop can still read the API.
   Restore CLIENT_ORIGIN=http://localhost:5173 (no trailing slash), save and restart Terminal 1.
   Refresh the page. CORS is a browser permission, not a login or authorization check.

## Postman Desktop
Import postman/Day2.postman_collection.json. Choose a request and click Send.
The included baseUrl is http://127.0.0.1:5050. Open Test Results to check the expected response.
For a manual POST select Body > raw > JSON. Use http://127.0.0.1:5050/api/messages
and send {"text":"   Good    morning   "}. Expect 201 and the cleaned string Good morning.
Refresh the page to see it. Use a duplicate request to try a correction.

01 GET  /api/health     200 database connected
02 GET  /api/messages   200 list, possibly []
03 POST /api/messages   201 saved as Good morning
04 POST /api/messages   400 only spaces
05 POST /api/messages   400 number instead of text
06 POST /api/messages   400 81 letters; remove one letter to get 201
07 GET  /api/message    404 missing final s
08 POST /api/messages   415 text/plain instead of application/json; fix the header AND body
09 POST /api/messages   400 missing JSON value

## Fix common mistakes
- Missing .env: check dir /a in backend. If missing run copy .env.example .env. Do not name it .env.txt.
- Cannot find package.json: type dir, then open the correct folder. Use npm ci separately in both folders.
- Database unavailable: check the server service, local port 27017 and MONGO_URI. Compass is only a viewer.
- Port busy: stop your earlier copy with Ctrl+C in its own terminal. Use ports 5050 and 5173 as supplied.
- An API check works but React fails: check CLIENT_ORIGIN, open localhost:5173 and restart the backend.
- 429: the class demo shares a 60 POST attempts per minute limit per server. Wait a minute.
- Do not start the local app from the root package.json. Local commands are in START_HERE.txt.

## Optional instructor demo: publish the same board
The online version uses ONE address. Express serves the built React files and /api on that address.
Use a dedicated, temporary database and only made-up examples. Anyone who can reach the demo can
read or submit text. This is not a private or production-ready board. Review hosting costs and
college permissions first. Do not put passwords, connection strings or backend/.env in Git.
Students do not need hosting accounts. For an offline class see the rehearsal below.

1. From the top folder, open a THIRD Command Prompt. Install Git if needed and sign into GitHub.
   Create an empty private repository (no README, license or gitignore). Copy its HTTPS URL.
   Run the following lines in order. Replace YOUR-HTTPS-URL with the copied URL before running it.
   Check the status before committing: backend/.env, node_modules and dist must not appear.
   The template backend/.env.example is safe to include. Do not continue if private files appear.

       git init
       git add .
       git status --short
       git commit -m "Day 2 board"
       git branch -M main
       git remote add origin YOUR-HTTPS-URL
       git push -u origin main

   If Git asks for your name and email, configure your approved Git identity and retry the commit.
   Authenticate through the GitHub browser prompt; do not paste a password into a repository URL.
2. Create a dedicated MongoDB Atlas project and cluster. Create a database user with readWrite on
   day2_board ONLY. Save a strong unique password privately. Choose Connect > Drivers > Node.js.
   Copy the URI and replace the placeholders. URL-encode special characters in credentials.
   Put /day2_board before the question mark; keep the supplied query options.
   Example shape only: mongodb+srv://USER:PASSWORD@HOST/day2_board?retryWrites=true&w=majority
3. In Render choose New > Web Service. Connect the repository and branch main, select Node
   and leave Root Directory empty. Select a suitable plan. Set Build Command to npm run build,
   Start Command to npm start, and Health Check Path to /api/health.
   Add NODE_ENV=production and MONGO_URI with the private Atlas URI in the environment settings.
   Render supplies PORT. Do not upload the local .env or set CLIENT_ORIGIN. Create the service.
4. On the service, open Connect > Outbound. Copy each outbound IP range into the Atlas project's
   IP access list under Network Access. These ranges can be shared with other services. Avoid
   opening the database to all addresses. The first start may fail until this list takes effect.
   Redeploy the latest commit in Render after the addresses are allowed.
5. Once live, open the service URL with /api/health at the end. Look for connected. Open the
   base HTTPS URL and submit a pretend message. Refresh. Atlas starts separately from local MongoDB.
   Set the collection variable baseUrl to that HTTPS URL without a final slash to test online.
   Restore http://127.0.0.1:5050 when returning to the local board.
6. When finished, remove the demo service, its dedicated database user and the access entries
   you added only for the exercise. Delete the temporary test data and resources when permitted.
   Confirm that no unwanted paid services remain. Never delete a shared class database.

### Rehearse the hosted layout without a cloud account
Stop both servers. In a new Windows Command Prompt in Day2_Message_Board, run:

    npm run build
    set NODE_ENV=production
    set PORT=5051
    set MONGO_URI=mongodb://127.0.0.1:27017/day2_rehearsal
    npm start

Open http://127.0.0.1:5051/ and http://127.0.0.1:5051/api/health on the same computer.
This rehearsal serves the page and API together, it does not publish a site. Stop with Ctrl+C
and close this terminal to discard the temporary variables. Restart as in START_HERE.txt.

### Instructor references
- https://expressjs.com/en/resources/middleware/cors.html
- https://nodejs.org/api/cli.html#--env-filefile
- https://learning.postman.com/docs/use/send-requests/create-requests/parameters/
- https://render.com/docs/web-services
- https://render.com/docs/outbound-ip-addresses
- https://www.mongodb.com/docs/atlas/security/ip-access-list/
- https://www.mongodb.com/docs/atlas/driver-connection/
#   M E R N _ P R O J E C T _ D A Y _ 2  
 #   M E R N _ P R O J E C T _ D A Y _ 2  
 #   M e s s e n g e r  
 #   M e s s e n g e r  
 #   M E R N _ P R O J E C T _ D A Y _ 2  
 