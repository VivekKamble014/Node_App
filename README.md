# Docker App Lab1 - Simple Node.js Application

A simple Node.js web application that displays "Hello" centered on the screen.

## Project Structure




```
docker_app_lab1/
├── server.js          # Express server
├── package.json       # Node.js dependencies
├── public/           # Static files directory
│   └── index.html    # Main HTML page
├── README.md         # This file
└── .gitignore        # Git ignore file
```

## Prerequisites

- Node.js (version 14 or higher)
- npm (Node Package Manager)

## Installation

1. Navigate to the project directory:
   ```bash
   cd docker_app_lab1
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Running the Application

### Windows System

1. Navigate to the project folder:
   ```cmd
   cd C:\docker_app_lab1
   ```

2. Install dependencies:
   ```cmd
   npm install
   ```

3. Start the server:
   ```cmd
   npm start
   ```

4. Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

### Linux System (VirtualBox)

1. Navigate to the project folder:
   ```bash
   cd /home/student/docker_app_lab1
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the server:
   ```bash
   npm start
   ```

4. Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

   **Note:** If running in VirtualBox, you may need to:
   - Configure port forwarding in VirtualBox settings
   - Or access via the VM's IP address instead of localhost

## Features

- Simple Express.js server
- Centered "Hello" message on screen
- Modern, responsive design
- Easy to deploy and migrate

## Port Configuration

The application runs on port 3000 by default. To change the port, set the `PORT` environment variable:

```bash
PORT=8080 npm start
```

## Stopping the Server

Press `Ctrl+C` in the terminal to stop the server.

## Migration Notes

When migrating from Windows to Linux:
1. Copy the entire `docker_app_lab1` folder to `/home/student/docker_app_lab1/`
2. Run `npm install` again in the Linux environment
3. Start the server using `npm start`

## License

ISC

# Node_App
