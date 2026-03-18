There are two kinds of posts:

## Status

The default, add some words into the textarea and press the publish button. Any markdown is valid.

Any tags are automatically linked to tag archives.

Permalinks for statuses are in the form of `/status/<integer>`.

```markdown
This is a status post #hello
```

## Page

This is a status plus YAML-parsed front-matter, this is metadata and will not be rendered.

```markdown
---
title: About me
---

Hi I'm John Sheeple and the example author of this site.
```

Slugs for pages are derived from the title on creation. The slug for the example above is `about-me` and the permalink is `/about-me`. _Good URLs don't change_ so although it's possible to set a slug in the front-matter, it's discouraged to do so. Instead let Lamb handle it.

# System types

The following sections of the site are special:

- `/tags/<name>` are tags linked in content
- `/search/<keywords>` search the content for keywords
- `/login` and `/logout` to login and out.
- `/feed` for the Atom newsfeed.

## Related

* [Drafts](https://github.com/svandragt/lamb/wiki/Drafts): Add `draft: true` to front-matter to save a post as a draft.
* [Menu Items](https://github.com/svandragt/lamb/wiki/Menu-Items): Page posts with slugs can be pinned as menu items.