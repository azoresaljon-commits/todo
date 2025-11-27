# TODO CRUD App

Simple TODO CRUD application using Express + SQLite with a minimal frontend.

Getting started

1. Open a terminal and change to the project folder:

```powershell
cd c:\laragon\www\sample
```

2. Install dependencies:

```powershell
npm install
```

3. Start the server:

```powershell
npm start
```

4. Open the app in your browser:

http://localhost:3000/

Notes

- The app stores data in `todos.db` in the project root. That file is ignored by `.gitignore`.
- API endpoints:
  - `GET /api/todos`
  - `POST /api/todos` { title }
  - `PUT /api/todos/:id` { title?, completed? }
  - `DELETE /api/todos/:id`
