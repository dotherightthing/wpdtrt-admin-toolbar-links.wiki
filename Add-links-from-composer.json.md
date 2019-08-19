## Summary

DTRT Admin Toolbar Links can automatically import links from a theme's `composer.json` file. This functionality is designed for themes that you manage the source code for.

### Status

* Stable @ 0.1.0

### Setup

1. Generate a `composer.json`: `php composer.phar init`
2. Add a `support` section to the generated file:
  ```
    "support": {
        "issues": "https://bitbucket.org/authorname/wpdtrt-themename/issues",
        "source": "https://bitbucket.org/authorname/wpdtrt-themename",
        "wiki": "https://bitbucket.org/authorname/wpdtrt-themename/wiki"
    },
  ```