Currently the logs are stored as a custom post type named `ai_log` and are accessible by the `Administrator` role (more specifically, access is limited to user with the `update_core` capability).

A new admin menu labeled *Logs* will be available just after the Settings menu.

![](http://i.imgur.com/L0WILUW.png)

<img width="1018" alt="Screen Shot 2020-05-14 at 4 13 47 PM" src="https://user-images.githubusercontent.com/346399/81981285-197bd880-95fe-11ea-8645-1bb0fa3569a8.png">

# Post/Term Logs
Logs that are handled through the Post/Term Meta Handlers can be viewed directly in the WordPress Admin

<img width="1147" alt="Screen Shot 2020-05-14 at 4 19 49 PM" src="https://user-images.githubusercontent.com/346399/81981782-c6eeec00-95fe-11ea-87da-41bfd27e92bb.png">

```php
new AI_Logger\Meta_Box\Post_Meta_Box\Post_Meta_Box( 'log_meta_key', 'Log Title' );
```

Post/Term logs are also viewable through the WP-CLI:

```bash
wp ai-logger display <object_type> <object_id> [--meta_key=<value>]
```