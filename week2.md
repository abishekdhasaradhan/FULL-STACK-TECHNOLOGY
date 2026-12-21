# Study and Installation of Node.js, Express.js, Angular and React.js

## 3. Introduction

Full-stack development is the process of developing both frontend and backend parts of a web application. It involves designing user interfaces, handling server-side operations, managing databases and connecting different components.

The following technologies are commonly used in full-stack development:

## 4. Study of Technologies

### 4.1 Node.js

**Definition:** Node.js is an open-source, cross-platform JavaScript runtime environment that allows JavaScript to execute outside a web browser.

**Features:**
- Fast execution using the V8 engine.
- Asynchronous and non-blocking operations.
- Event-driven architecture.
- Cross-platform support.
- Open-source environment.

**Applications:**
- Backend development.
- Server-side programming.
- REST API development.
- Real-time applications.

### 4.2 Express.js

**Definition:** Express.js is a lightweight web application framework built on Node.js. It is used to develop web servers and REST APIs.

**Features:**
- Simple and flexible framework.
- Middleware support.
- Routing functionality.
- Easy HTTP request handling.
- Supports API development.

**Applications:**
- Web server development.
- REST API creation.
- Backend application development.
- Database connectivity.

### 4.3 Angular

**Definition:** Angular is an open-source frontend web application framework developed and maintained by Google. It is used to build dynamic and single-page applications.

**Features:**
- Component-based architecture.
- Two-way data binding.
- Dependency injection.
- TypeScript support.
- Built-in routing.

**Applications:**
- Single-page applications.
- Enterprise web applications.
- Dynamic websites.
- Dashboard development.

### 4.4 React.js

**Definition:** React.js is an open-source JavaScript library developed by Meta for building interactive and reusable user interfaces.

**Features:**
- Component-based architecture.
- Virtual DOM.
- Reusable components.
- One-way data flow.
- Efficient user interface updates.

**Applications:**
- Interactive websites.
- E-commerce applications.
- Social media interfaces.
- Single-page applications.

## 5. Installation Procedures

### 5.1 Installation of Node.js

1. Visit https://nodejs.org/
2. Download the LTS version for Windows.
3. Run the installer and complete the installation.
4. Open the VS Code terminal.
5. Verify the installation:

```bash
node -v
npm -v
```

### 5.2 Installation of Express.js

1. Create a folder named `ExpressProject`.
2. Open the folder in VS Code.
3. Initialize the project:

```bash
npm init -y
```

4. Install Express.js:

```bash
npm install express
```

5. Create an `app.js` file and add the following code:

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Welcome to Express.js');
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

6. Run the application:

```bash
node app.js
```

7. Open `http://localhost:3000` in the browser.

### 5.3 Installation of Angular

1. Open the VS Code terminal.
2. Install Angular CLI:

```bash
npm install -g @angular/cli
```

3. Create a new Angular project:

```bash
ng new my-angular-app
```

4. Navigate to the project folder:

```bash
cd my-angular-app
```

5. Start the application:

```bash
ng serve --open
```

6. Open `http://localhost:4200` in the browser.

### 5.4 Installation of React.js

1. Open the VS Code terminal.
2. Create a React project using Vite:

```bash
npm create vite@latest my-react-app -- --template react
```

3. Navigate to the project folder:

```bash
cd my-react-app
```

4. Install dependencies:

```bash
npm install
```

5. Start the application:

```bash
npm run dev
```

6. Open the local URL displayed in the terminal, usually `http://localhost:5173`.

## 6. Comparison of Technologies

| Technology | Type | Purpose |
|---|---|---|
| Node.js | Runtime Environment | Backend execution |
| Express.js | Web Framework | Server and API development |
| Angular | Frontend Framework | Web application development |
| React.js | JavaScript Library | User interface development |

## 7. Applications of Full Stack Technologies

- E-commerce websites.
- Online learning platforms.
- Social networking applications.
- Banking applications.
- Real-time chat applications.
- Content management systems.

## 8. Result

Thus, Node.js, Express.js, Angular and React.js were studied successfully. Their features, applications and installation procedures were understood. The technologies were used to understand the basic requirements of full-stack web development.
