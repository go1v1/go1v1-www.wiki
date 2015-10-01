Pairing ensures a given **Go 1v1** user owns a given **LoL** account.
To do so, it needs to authenticate the user on both platforms.

The pairing process is as follow:

- A `GET /pair` request
  - it generates a token with 1 hour TTL.
  - it stores it in a cookie with the `HttpOnly` flag.
- A `POST /pair` request with both token and summoner.
  - it validates the token.
  - it checks if a rune page has the same as the token.

[anonymous authentication]: https://www.firebase.com/docs/web/guide/login/anonymous.html
[custom authentication]: https://www.firebase.com/docs/web/guide/login/custom.html#section-authenticating-clients