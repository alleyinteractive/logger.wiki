Welcome! Logger is a [Monolog](https://github.com/Seldaek/monolog/) based plugin to provide easy-to-use ways to log from WordPress.

- [How To Use It](How-to-Use)
- [Available Log Handlers](Log-Handlers)
- [How to View Logs](Viewing-Logs)
- [Garbage Collector](Garbage-Collector)
- [To do/roadmap](To-Do)

## Quick Example

```php
<?php
ai_logger()->error( 'Example error log.', [ 'user_id' => 1234 ] );
```

<img width="1018" alt="Screen Shot 2020-05-14 at 4 13 47 PM" src="https://user-images.githubusercontent.com/346399/81981285-197bd880-95fe-11ea-8645-1bb0fa3569a8.png">