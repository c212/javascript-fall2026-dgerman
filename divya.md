# MERN Todo Application — Setup Guide

Build and run a MongoDB, Express, React, and Node.js Todo application on `silo.cs.indiana.edu`.

## Table of Contents

1. [Configure Your Ports](#1-configure-your-ports)
2. [Create the Project Directory](#2-create-the-project-directory)
3. [Set Up Node.js and Backend Dependencies](#3-set-up-nodejs-and-backend-dependencies)
4. [Create the Backend Files](#4-create-the-backend-files)
5. [Add the Backend Code](#5-add-the-backend-code)
6. [Create the React Project](#6-create-the-react-project)
7. [Add the React Components and Code](#7-add-the-react-components-and-code)
8. [Run the Application](#8-run-the-application)
9. [Verify the Application](#9-verify-the-application)
10. [Stop the Application](#10-stop-the-application)

## 1. Configure Your Ports

Find your ports for Node, MongoDB and React from [Labs](https://homes.luddy.indiana.edu/dgerman/2026/fall/classes/labs.html). Replace every occurrence of `<MONGO_PORT>`, `<NODE_PORT>`, and `<REACT_PORT>` in the commands and code below with your assigned port numbers.

## 2. Create the Project Directory

```bash
mkdir mern-todo-app
cd mern-todo-app
```

## 3. Set Up Node.js and Backend Dependencies

### 3.1 Install NVM (if needed)

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
```

### 3.2 Install and select Node.js 18

```bash
nvm install 18
nvm use 18
```

### 3.3 Initialize the Node.js project and install dependencies

```bash
npm init -y
npm install express mongoose@5.13.23 body-parser cors
```

## 4. Create the Backend Files

```bash
touch index.js

mkdir models
touch models/Todo.js

mkdir routes
touch routes/todoRoutes.js
```

## 5. Add the Backend Code

Copy the following code into the corresponding files.

### 5.1 `index.js`

```js
// index.js

const express = require('express');
const mongoose = require('mongoose');
const bodyParser = require('body-parser');
const cors = require('cors');

const app = express();
const PORT = process.env.PORT || <NODE_PORT>;

app.use(bodyParser.json());
app.use(cors());

const todoRoutes = require('./routes/todoRoutes');
app.use('/api/todos', todoRoutes);

mongoose.connect('mongodb://silo.cs.indiana.edu:<MONGO_PORT>/todoapp', {
  useNewUrlParser: true,
  useUnifiedTopology: true,
});

const db = mongoose.connection;
db.on('error', console.error.bind(console, 'connection error:'));
db.once('open', () => {
  console.log('Connected to MongoDB');
});

app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```

### 5.2 `models/Todo.js`

```js
// models/Todo.js

const mongoose = require('mongoose');

const todoSchema = new mongoose.Schema({
  text: { type: String, required: true },
  completed: { type: Boolean, default: false },
  createdAt: { type: Date, default: Date.now },
});

const Todo = mongoose.model('Todo', todoSchema);

module.exports = Todo;
```

### 5.3 `routes/todoRoutes.js`

```js
// routes/todoRoutes.js

const express = require('express');
const Todo = require('../models/Todo');

const router = express.Router();

// Create a new todo
router.post('/', async (req, res) => {
  try {
    const todo = new Todo({
      text: req.body.text,
    });
    await todo.save();
    res.status(201).json(todo);
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});

// Get all todos
router.get('/', async (req, res) => {
  try {
    const todos = await Todo.find();
    res.status(200).json(todos);
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});

// Update a todo
router.put('/:id', async (req, res) => {
  try {
    const todo = await Todo.findByIdAndUpdate(req.params.id, req.body, { new: true });
    res.status(200).json(todo);
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});

// Delete a todo
router.delete('/:id', async (req, res) => {
  try {
    await Todo.findByIdAndDelete(req.params.id);
    res.status(200).json({ message: 'Todo deleted successfully' });
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});

module.exports = router;
```

## 6. Create the React Project

From the `mern-todo-app` project root, run:

```bash
npx -y create-react-app client
cd client
npm install axios

mkdir src/components
cd src/components

touch TodoForm.js
touch TodoItem.js
touch TodoList.js
```

## 7. Add the React Components and Code

Use the following file paths relative to the project root.

### 7.1 `client/src/components/TodoForm.js`

```js
// src/components/TodoForm.js

import React, { useState } from 'react';

const TodoForm = ({ addTodo }) => {
  const [text, setText] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    addTodo(text);
    setText('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Add a new todo"
      />
      <button type="submit">Add</button>
    </form>
  );
};

export default TodoForm;
```

### 7.2 `client/src/components/TodoItem.js`

```js
// src/components/TodoItem.js

import React from 'react';

const TodoItem = ({ todo, updateTodo, deleteTodo }) => {
  const toggleComplete = () => {
    updateTodo(todo._id, { ...todo, completed: !todo.completed });
  };

  return (
    <div>
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={toggleComplete}
      />
      <span style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}>
        {todo.text}
      </span>
      <button onClick={() => deleteTodo(todo._id)}>Delete</button>
    </div>
  );
};

export default TodoItem;
```

### 7.3 `client/src/components/TodoList.js`

```js
// src/components/TodoList.js

import React, { useEffect, useState } from 'react';
import axios from 'axios';
import TodoItem from './TodoItem';
import TodoForm from './TodoForm';

const TodoList = () => {
  const [todos, setTodos] = useState([]);

  useEffect(() => {
    fetchTodos();
  }, []);

  const fetchTodos = async () => {
    const response = await axios.get('http://silo.cs.indiana.edu:<NODE_PORT>/api/todos');
    setTodos(response.data);
  };

  const addTodo = async (text) => {
    const response = await axios.post('http://silo.cs.indiana.edu:<NODE_PORT>/api/todos', { text });
    setTodos([...todos, response.data]);
  };

  const updateTodo = async (id, updatedTodo) => {
    const response = await axios.put(`http://silo.cs.indiana.edu:<NODE_PORT>/api/todos/${id}`, updatedTodo);
    setTodos(todos.map(todo => (todo._id === id ? response.data : todo)));
  };

  const deleteTodo = async (id) => {
    await axios.delete(`http://silo.cs.indiana.edu:<NODE_PORT>/api/todos/${id}`);
    setTodos(todos.filter(todo => todo._id !== id));
  };

  return (
    <div>
      <h1>Todo List</h1>
      <TodoForm addTodo={addTodo} />
      {todos.map(todo => (
        <TodoItem
          key={todo._id}
          todo={todo}
          updateTodo={updateTodo}
          deleteTodo={deleteTodo}
        />
      ))}
    </div>
  );
};

export default TodoList;
```

### 7.4 `client/src/App.js`

```js
// src/App.js

import React from 'react';
import TodoList from './components/TodoList';

function App() {
  return (
    <div className="App">
      <TodoList />
    </div>
  );
}

export default App;
```

### 7.5 Configure the React port in `client/package.json`

Update the `start` script in the existing `scripts` object (the snippet below is illustrative, not a complete JSON file):

```json
{
    ...
    "scripts": {
        "start": "PORT=<REACT_PORT> react-scripts start",
        ...
    },
    ...
}
```

## 8. Run the Application

Now your project should look something like this

```bash
mern-todo-app
├── client
│   ├── package.json
│   ├── node_modules/
│   └── src
│       ├── App.css
│       ├── App.js
│       └── components
│           ├── TodoForm.js
│           ├── TodoItem.js
│           └── TodoList.js
├── package.json
├── node_modules/
├── index.js
├── mean
│   └── documents
├── models
│   └── Todo.js
└── routes
    └── todoRoutes.js
```

Start MongoDB first, then the Node.js server, and finally React. Use separate terminal sessions as needed.

### 8.1 Start MongoDB

Add MongoDB binary path below given by professor to PATH and run the following from `mern-todo-app/mean`:

```bash
export LOCALMONGO="/nobackup/dgerman/a290-js-fall-2024/mongodb/mongodb/bin"
export PATH=$LOCALMONGO:$PATH

# go back to mearn-todo-app folder and create mean and documents folder if not already created
mkdir -p mean/documents
cd mean
numactl --interleave=all mongod --bind_ip silo.cs.indiana.edu --port <MONGO_PORT> --dbpath documents &
```

### 8.2 Start the Node.js server

From `mern-todo-app`:

```bash
node index.js &
```

### 8.3 Start the React frontend

From `mern-todo-app/client`:

```bash
NODE_OPTIONS=--max-old-space-size=4096 npm start
```

## 9. Verify the Application

- **MongoDB:** `http://silo.cs.indiana.edu:<MONGO_PORT>`
- **Todo API:** `http://silo.cs.indiana.edu:<NODE_PORT>/api/todos`
- **React frontend:** `http://silo.cs.indiana.edu:<REACT_PORT>`

Try creating, completing, and deleting a todo in the React frontend. The API endpoint should return the saved todos as JSON.

## 10. Stop the Application

Stop the React frontend with `Ctrl+C` in its terminal. For the background Node.js and MongoDB processes, run `jobs -l` in the same shell where they were started, then stop each using its actual job number with `kill %<JOB_NUMBER>` (or bring it to the foreground with `fg %<JOB_NUMBER>` and press `Ctrl+C`).

```bash
jobs -l
# Example only; replace job numbers with the ones shown by jobs -l
kill %1
kill %2
```

Note: Background jobs may not appear in `jobs -l` if you are using a different shell session.
