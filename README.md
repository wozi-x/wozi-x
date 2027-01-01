# Mac setup

In Terminal, run this as your usual Mac user without `sudo`.

```sh
curl -fsSL https://wozi-x.github.io/mac | /bin/bash -p
```

- **1 · Work** runs the [public installer](https://github.com/wozi-x/MacSetupWork) without a personal GitHub login.
- **2 · Personal** sets up private apps and development tools. GitHub sign-in is required.

To see the last setup choice and installed tools without changing the Mac, run

```sh
curl -fsSL https://wozi-x.github.io/mac | /bin/bash -p -s -- --status
```

[Usage and local configuration](https://github.com/wozi-x/wozi-x.github.io#readme)
