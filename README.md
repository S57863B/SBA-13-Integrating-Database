# Zenith Product API

A lightweight RESTful API for managing product inventory, built with Node.js, Express, and MongoDB.

## Dependencies

- **express**
- **mongoose**
- **dotenv**

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/S57863B/SBA-13-Integrating-Database
   cd zenith-api
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the root directory:
   ```
   PORT=5000
   MONGO_URI=mongodb+srv://<user>:<password>@cluster0.xxxxx.mongodb.net/zenith?retryWrites=true&w=majority
   ```

## How to Start

```bash
node server.js
```

You should see:
```
Server running on port 5000
MongoDB Connected: cluster0.xxxxx.mongodb.net
```