# Setting Up the Server

## Overview
The server is built with Node.js and Express.js, providing RESTful API endpoints for managing blog posts. MongoDB is used as the database.

---

## Steps to Set Up the Server

1. **Navigate to the Server Directory**:
   ```bash
   cd server

2. **Install Dependencies: Run the following command to install required packages:**:
   ```bash
   npm install

3. **Configure Environment Variables:
Create a .env file in the server folder.
Add the following content**:
   ```makefile
   MONGO_URI=<your_mongodb_connection_string>

4. **Start the Server: Run the server with:**:
   ```bash
   node server.js

By default, the server runs on port 4000.

## Common Issues

1.Server Not Starting:

Ensure all dependencies are installed with npm install.
Verify the .env file contains a valid MongoDB connection string.

2.Database Connection Error:

Ensure MongoDB is running or your MongoDB Atlas connection string is correct.

