# Node.js CRUD API: Tea Manager

A beginner-friendly **REST API built with Node.js and Express** showing all four CRUD operations (Create, Read, Update, Delete) on a list of teas. Data is kept in memory, so no database is needed.

## API endpoints

Base URL: `http://localhost:3000`

| Method | Endpoint | Body | Description |
|---|---|---|---|
| GET | `/` | | Health check: returns a hello message |
| POST | `/teas` | `{ "name": "Masala Chai", "price": 20 }` | Add a tea (201 Created) |
| GET | `/teas` | | List all teas |
| GET | `/teas/:id` | | Get one tea (404 if not found) |
| PUT | `/teas/:id` | `{ "name": "Green Tea", "price": 30 }` | Update a tea |
| DELETE | `/teas/:id` | | Delete a tea |

## Try it

```bash
curl -X POST http://localhost:3000/teas -H "Content-Type: application/json" -d '{"name":"Masala Chai","price":20}'
curl http://localhost:3000/teas
curl -X PUT http://localhost:3000/teas/1 -H "Content-Type: application/json" -d '{"name":"Ginger Tea","price":25}'
curl -X DELETE http://localhost:3000/teas/1
```

Or use Postman / Thunder Client with the same requests.

## Tech stack

Node.js · Express · ES modules · nodemon (auto-restart)

## Run it locally

```bash
git clone https://github.com/lalitasavale/Nodejs_Crud_APIs.git
cd Nodejs_Crud_APIs
npm install
npm start          # nodemon index.js → http://localhost:3000
```

> Data is stored in an array, so it resets every time the server restarts.
