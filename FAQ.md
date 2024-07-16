#Frequently Asked Questions (FAQ)
## General Questions
### What is Logr.js?  
Logr.js is a lightweight logging library for Node.js applications. It provides flexible logging options to output messages to the console or a file.

### How do I install Logr.js?  
To install Logr.js, use npm:  
```bash
npm install logr-js
```
For detailed installation instructions, refer to the Installation Guide.  
  
## Usage Questions  
### How can I log messages to the console?  
You can enable console output using the logger.output property:
```javascript
const { Logger } = require('logr-js');
const logger = new Logger();

logger.output = true; // Enable console output
```
  
### Can I customize the log file path?  
No, currently you cannot. Maybe in a future update you can 😉.  
  
### What types of log messages does Logr support?  
Logr supports three types of log messages: 'log', 'warn', and 'error'.  
Example usage:  
```javascript
logr.log('This is a log message', 'log');
logr.log('This is a warning message', 'warn');
logr.log('This is an error message', 'error');
```
## Troubleshooting  
### Why am I getting an error "Log file path is not set"?  
Ensure you have called `logger.newLog()` before attempting to log messages to a file. This method sets the log file path.  
  
### How can I handle errors when logging to a file?
Use error handling in your application to manage file system errors or invalid log messages passed to logger.log(). 
Example:
```javascript
try {
  logger.log('Error message', 'error');
} catch (error) {
  console.error('Failed to log message:', error);
}
```
  
## Contributing  
### How can I contribute to Logr?  
We welcome contributions! Please refer to the Contributing Guide for guidelines on how to contribute to Logr.  