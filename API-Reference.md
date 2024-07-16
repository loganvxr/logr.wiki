# API Reference

## Logger Class

The `Logger` class provides methods for logging messages to the console or a file.

### `new Logger()`

Creates a new instance of the Logger class.

#### Example

```javascript
const { Logger } = require('logr-js');
const logr = new Logger();
```
  
### `logr.output`
Setter for enabling or disabling console output.  
#### Example

```javascript
logr.output = true; // Enable console output
logr.output = false; // Disable console output
```
   
### `logr.newLog()`
Creates a new log in the `logs` directory
#### Example

```javascript
logr.newLog();
```
  
### `logr.log(text, type)`
Logs a message to either the console and the file or just the file (based on configuration)
- `text`: The message to log
- `type`: The type of log message ('log', 'warn', 'error)
#### Example 
```javascript
logr.log('This is a log message', 'log');
logr.log('This is a warning message', 'warn');
logr.log('This is an error message', 'error');
```
  
### Error Handling
Methods in the `Logger` class throw errors in case of invalid parameters or file system issues.
  
### Best Practices
- Use `logr.output` to control where log messages are sent (console & file, or just file).
- Always call `logr.newLog()` before logging to a file to ensure the log file path is set.
- Validate inputs (`text` and `type`) before calling the `logr.log()` to prevent errors
