## Query Monitor

A Query Monitor handler allows piping to the query monitor on the page, providing helpful debug information about the current WordPress request.

- [`AI_Logger\Handler\Query_Monitor_Handler`](https://github.com/alleyinteractive/logger/blob/develop/inc/handler/class-query-monitor-handler.php)

## Post / Term Handlers
The plugin includes Monolog Handlers for logging directly to a Post's or Term's meta. By logging to a object's meta, you can drill down into specific events that relate to the object very quickly. Both handlers require the additional `$object_id` and optional `$log_key` parameters on the handler's constructor.

- [`AI_Logger\Handler\Post_Meta_Handler`](https://github.com/alleyinteractive/logger/blob/develop/inc/handler/class-post-meta-handler.php)
- [`AI_Logger\Handler\Term_Handler`](https://github.com/alleyinteractive/logger/blob/develop/inc/handler/class-term-meta-handler.php)