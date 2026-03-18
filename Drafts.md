Posts can be saved as drafts by adding `draft: true` to the front-matter. 

When logged in, all drafts are available from `/drafts`. 

Feed ingested posts are saved as drafts by default to prioritize authorship over syndication. Should you prefer, add `feeds_draft = false` to the site settings and they will be published instead.

## Related

* [Post Types](https://github.com/svandragt/lamb/wiki/Post-Types): Front-matter is used to set `draft: true`.
* [Cross-posting](https://github.com/svandragt/lamb/wiki/Cross-posting): Feed ingestion that produces drafts.
* [Cron Scheduled Tasks](https://github.com/svandragt/lamb/wiki/Cron-Scheduled-Tasks): The cron endpoint triggers feed ingestion.