# Usage Guide

## Basic Usage

To get started with Logr, follow these simple steps:

1. **Install Logr:**

   ```bash
   npm install logr-v1
   ```
  
2. **Import Logr**
   ```javascript
   const { Logger } = require('logr-v1')
   ```
  
3. **Create a Logr Instance**
   ```javascript
   const logr = new Logger();
   ```
  
4. **Enable Console Output**
   ```javascript
   logr.output = true
   ```
  
5. **Create a New Log File**
   ```javascript
   logr.newLog();
   ```
  
6. **Log Messages**
   ```javascript
   logr.log('This is a log message', 'log');
   logr.log('This is a warning message', 'warn');
   logr.log('This is an error message', 'error');
   ```
  
## Advanced Usage
### Integration with Express.JS
Logr integrates seamlessly with Express.js for logging HTTP requests and responses:
```javascript
const express = require('express');
const { Logger } = require('logr-js');

const app = express();
const logger = new Logger();

// Middleware to log requests
app.use((req, res, next) => {
  logger.log(`Incoming request: ${req.method} ${req.url}`, 'log');
  next();
});

// Example route
app.get('/', (req, res) => {
  logger.log('GET request received', 'log');
  res.send('Hello, Logr.js!');
});

app.listen(3000, () => {
  logger.log('Server started on port 3000', 'log');
});
```
For more examples, please refer to the Examples page.