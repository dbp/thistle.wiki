## Caching

Expression level caching:

- key is hashed code
- after eval, store key with each source so that it can be invalidated

Page level caching:

- entire pages should be cached. key is url.
- expiration is done similarly to expressions - collect all sources from entire page, register key with each source.

