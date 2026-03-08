Lamb does not need a configuration file, it will run happily without it. It does provide a settings page after logging in where the instance can be configured.

The defaults:

```ini
author_email = joe.sheeple@example.com
author_name = Joe Sheeple
site_title = My Microblog
posts_per_page 10;

# To change themes, set to another directory within src/themes/
theme = default
```

Optional features:

```
# 404 pages will be redirected to the same path on the specified domain.
404_fallback = https://my.oldsite.com

## Related
* [Setting up Cross-Posting](https://github.com/svandragt/lamb/wiki/Cross-posting#setup) requires site configuration changes.