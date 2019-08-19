## Summary

DTRT Admin Toolbar Links can automatically import links from a theme's `composer.json` file. This functionality is designed for themes that you manage the source code for.

### Status

* Stable @ 0.1.0

### Setup

1. [Install Composer](https://getcomposer.org/download/)
1. Generate a `composer.json` file:
  ```
  composer init
  ```
  If you're unsure how to answer a prompt, leave it blank or enter `no`
1. Add a `support` section to the generated file:
  ```
    "support": {
        "issues": "https://bitbucket.org/username/wpdtrt-themename/issues",
        "source": "https://bitbucket.org/username/wpdtrt-themename",
        "wiki": "https://bitbucket.org/username/wpdtrt-themename/wiki"
    },
  ```
  or
  ```
    "support": {
        "issues": "https://github.com/username/wpdtrt-themename/issues",
        "source": "https://github.com/username/wpdtrt-themename",
        "wiki": "https://github.com/username/wpdtrt-themename/wiki"
    },
  ```