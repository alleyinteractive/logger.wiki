Javascript logging can be enabled to allow logs to be collected from the front-end.

## Enabling
``` php
add_filter( 'ai_logger_enable_js_logging', '__return_true' );
```

## Usage
```js
window.aiLogger = window.aiLogger || [];
window.aiLogger.push(['log message', { argumentsToInclude: 'value' }]);
```

The system will include additional information about the current request (such as the URL, current user, etc.) by default. Pass the `window.aiLogger` array on the page a log message and arguments to store.

