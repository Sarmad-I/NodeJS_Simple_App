
# Express.js User API – Code Description

## 1. Importing Modules

```javascript
const express = require("express");
const users = require("./MOCK_DATA.json");
```

- `express`: Imports the Express.js framework to create a web server and APIs.
- `MOCK_DATA.json`: Imports user data from a JSON file.

## 2. Creating the Express Application

```javascript
const app = express();
const PORT = 8000;
```

- `express()`: Creates an Express application.
- `app`: Stores the Express application.
- `PORT`: Defines the port number on which the server will run.

## 3. GET All Users (JSON)

```javascript
app.get("/api/users", (req, res) => {
    return res.json(users);
});
```

- `app.get()`: Defines a GET request route.
- `/api/users`: API endpoint for retrieving all users.
- `req`: Contains information about the incoming request.
- `res`: Sends a response to the client.
- `res.json(users)`: Returns all users in JSON format.

## 4. GET All Users (HTML)

```javascript
app.get("/users", (req, res) => {
    const html = `
        <ul>
            ${users.map((user) => `<li>${user.first_name}</li>`).join("")}
        </ul>
    `;
    return res.send(html);
});
```

- `/users`: Defines a route that displays users in HTML format.
- `map()`: Iterates over the users array and creates an HTML list item for each user.
- `user.first_name`: Gets the first name of each user.
- `join("")`: Combines all generated list items into one string.
- `res.send(html)`: Sends the generated HTML to the browser.

## 5. GET a Single User by ID

```javascript
app.get("/api/users/:id", (req, res) => {
    const id = Number(req.params.id);
    const user = users.find((user) => user.id === id);

    if (!user) {
        return res.status(404).json({ message: "User not found" });
    }

    return res.json(user);
});
```

- `/api/users/:id`: Defines a dynamic route where `:id` represents the user's ID.
- `req.params.id`: Retrieves the ID from the URL.
- `Number()`: Converts the ID from a string into a number.
- `find()`: Searches the users array for a user with the matching ID.
- `if (!user)`: Checks whether the user exists.
- `res.status(404)`: Returns a 404 Not Found status if the user does not exist.
- `res.json(user)`: Returns the matching user's information.

## 6. Express Route Chaining

```javascript
app.route("/api/users/:id")
    .get((req, res) => {
        const id = Number(req.params.id);
        const user = users.find((user) => user.id === id);

        if (!user) {
            return res.status(404).json({ message: "User not found" });
        }

        return res.json(user);
    })
    .put((req, res) => {
        return res.json({ status: "Pending" });
    })
    .patch((req, res) => {
        return res.json({ status: "Pending" });
    })
    .delete((req, res) => {
        return res.json({ status: "Pending" });
    });
```

`app.route()` allows multiple HTTP methods to be defined for the same URL.

### HTTP Methods

- **GET:** Retrieves a specific user's information.
- **PUT:** Used to update an entire user record.
- **PATCH:** Used to update specific fields of a user record.
- **DELETE:** Used to delete a user record.

Currently, PUT, PATCH, and DELETE return a pending message. They do not modify or delete the actual data.

## 7. Starting the Server

```javascript
app.listen(PORT, () => {
    console.log(`Server is starting on Port ${PORT}`);
});
```

- `app.listen()`: Starts the Express server.
- `PORT`: Specifies port `8000`.
- `console.log()`: Displays a message when the server starts successfully.

## 8. API Endpoints

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/users` | Retrieve all users in JSON |
| GET | `/users` | Display all users in HTML |
| GET | `/api/users/:id` | Retrieve a specific user |
| PUT | `/api/users/:id` | Update an entire user |
| PATCH | `/api/users/:id` | Update specific user fields |
| DELETE | `/api/users/:id` | Delete a user |

## 9. Running the Project

Run the following command in your terminal:

```bash
node index.js
```

Open the following URL in your browser:

```text
http://localhost:8000/api/users
```

**Note:** Replace `index.js` with the actual name of your JavaScript file if it is different.
