# Assignment 10 - How to run

Install once:  npm install -g json-server@0.17.4

Each question has its own folder, db.json and port. Start the server, then open index.html in the browser.

| Q  | Command (run inside the folder)               | Port |
|----|-----------------------------------------------|------|
| Q1 | json-server --watch db.json --port 3001       | 3001 |
| Q2 | json-server --watch db.json --port 3002       | 3002 |
| Q3 | json-server --watch db.json --port 3003       | 3003 |
| Q4 | json-server --watch db.json --port 3004       | 3004 |
| Q5 | json-server --watch db.json --port 3005       | 3005 |
| Q6 | json-server --watch db.json --port 3006       | 3006 |

Testing tips
- Q2: stop the server, then flip a toggle -> UI reverts and shows an error.
- Q4: open q4/index.html?fail=orders to simulate one failing endpoint.
- Q5: pick Saturday/Sunday to see "No classes today."
- Q6: try aarav@gmail.com -> "Email already registered."
