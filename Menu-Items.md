Lamb support menu items through the `src/config.ini` configuration file, in a section called `menu_items`:

```ini
# Example src/config.ini

[menu_items]
Home = ?home
About me = about-me
View Source = https://github.com/svandragt/lamb
```
Menu labels are used as key, whilst the value are the links. When a slug (`about-me`) is used then the matching post will not be loaded in the timeline (see [Page post-types](https://github.com/svandragt/lamb/wiki/Post-Types#page)).

The Home link here is a workaround for not being able to use an empty link.

Links can also point to external resources.

## Related

* [Site Configuration](https://github.com/svandragt/lamb/wiki/Site-Configuration): More information on `config.ini`.