Lamb has an scheduled task endpoint that can be called periodically to run tasks in the background, available at `/_cron`.

The following tasks run periodically:

1. [Crossposting](https://github.com/svandragt/lamb/wiki/Cross-posting) new content from feeds.

Note that the feed system has its own rate limiting system to prevent sending too many requests to the feed provider, so checking more often than every 30 minutes or so is not typically useful.

## How-to

There are many ways to call a URL periodically, for example the linux cron system can be setup as follows:

```
# Schedule taks every 30 minutes
*/30 * * * * /usr/bin/curl -s https://example.com/_cron > /dev/null 2>&1
```