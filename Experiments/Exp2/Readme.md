# Installation of Full Stack Technologies

## 1. Aim

To install and configure the necessary software, tools and technologies required for full-stack web application development.

## 2. Objective

- To understand the fundamentals of full-stack development.
- To install frontend and backend development technologies.
- To configure the database environment.
- To verify the successful installation of development tools.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Web page structure |
| CSS | Styling and designing web pages |
| JavaScript | Web page functionality |
| React.js | Frontend development |
| Node.js | Backend runtime environment |
| Express.js | Backend framework |
| MongoDB | Database management |
| Git | Version control |
| GitHub | Source code management |
| VS Code | Code editor |

## 4. Installation Procedure

### Step 1: Install Visual Studio Code

- Visit https://code.visualstudio.com/
- Download the installer for the respective operating system.
- Complete the installation process.
- Launch Visual Studio Code.

### Step 2: Install Node.js and NPM

- Visit https://nodejs.org/
- Download the LTS version of Node.js.
- Complete the installation process.
- Verify the installation using the following commands:

```
node -v
npm -v
```

### Step 3: Install Git

- Visit https://git-scm.com/
- Download and install Git.
- Verify the installation:

```
git --version
```

Configure Git:

```
git config --global user.name "Your Name"
git config --global user.email "Your Email"
```

### Step 4: Install React.js

Create a React application using Vite:

```
npm create vite@latest frontend -- --template react
cd frontend
npm install
npm run dev
```

Open the localhost URL displayed in the terminal to view the React application.

### Step 5: Install Express.js

Create a backend project:

```
mkdir backend
cd backend
npm init -y
npm install express
```

### Step 6: Install MongoDB

- Visit https://www.mongodb.com/
- Download MongoDB Community Server.
- Install MongoDB and MongoDB Compass.
- Start the MongoDB service.
- Connect using the local connection URL:

```
mongodb://localhost:27017
```

Install Mongoose in the backend project:

```
npm install mongoose
```

### Step 7: Configure GitHub

- Create an account on https://github.com/
- Create a new empty repository.
- Open the project root directory in the terminal.
- Initialize the local Git repository.
- Exclude node_modules and .env files using .gitignore.
- Upload the project using the following commands:

```
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin YOUR_REPOSITORY_URL
git push -u origin main
```

## 5. Full Stack Architecture

```
Frontend (React.js)
        |
        v
Backend (Node.js + Express.js)
        |
        v
Database (MongoDB)
```

## 6. Expected Output

- Successful installation of Node.js and NPM.
- Successful configuration of Git and GitHub.
- React application running on localhost.
- Express.js installed in the backend environment.
- MongoDB database connection established.

## 7. Learning Outcomes

- Understood the components of full-stack web development.
- Learned to install and configure development tools.
- Gained knowledge of frontend, backend and database technologies.
- Understood version control and repository management using GitHub.

## 8. Result

The required full-stack development technologies were installed and configured successfully, and the development environment was prepared for building full-stack web applications.

