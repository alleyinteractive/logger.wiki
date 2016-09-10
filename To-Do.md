# Additional Feature Ideas

* Add optional `wp_mail` functionality, possibly limited to `critical` level log entries.
* Add a Fieldmanager settings page to allow some configuration (especially if we implement a `wp_mail` feature). We might also want to have settings for the throttling time limit in addition to the existing filter.
* Customize the admin dashboard a little bit using CSS to color code the rows based on severity level
* Add optional `$args` option to **also** display a dismissible `admin_notices` banner for the user that experienced the error. (Maybe just as a way to have the user file a ticket that something went wrong).