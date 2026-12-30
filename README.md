# Valjean blog example

A sample blog converted from WordPress to [Hugo](https://gohugo.io/) by [Valjean](https://valjean.app/), published at [blog-example.valjean.app](https://blog-example.valjean.app/). It isn't a real site, and its text is filler.

To repeat the conversion, install Valjean and Hugo, then run these from this folder:

```bash
valjean convert --force blog.newclarity.us.yaml
```

```bash
hugo
```

`wordpress/blog.sql` is the old WordPress database, with 300 posts, 10 pages and 721 comments. Its two user accounts are made up and have no passwords. The WordPress site's address was `blog.newclarity.us`, so the file with the choices for the conversion is `blog.newclarity.us.yaml`.

## Where the content came from

- Posts, pages, comments and terms: a cut-down copy of [Big Dummy](https://github.com/boogah/big-dummy), licensed GPL-3.0 (see `LICENSE`). Links, commenters' sites and e-mail addresses were changed to `example.com`.
- Photos: crops of CC0 (public domain) pictures from WordPress's Twenty Twenty-Four and Twenty Twenty-Five themes. Big Dummy's own photos are no longer online.
