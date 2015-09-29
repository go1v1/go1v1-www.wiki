Pairing ensures a given **Go 1v1** user owns a given **LoL** account.
To do so, it needs to authenticate the user on both platforms, using a token.

To simplify development token generation and validation is done using **Firebase** anonymous authentication system.
The process is as follows:

- The **app** uses [anonymous authentication] to generate a token.
- The **app** sends the token and summoner name to the **server**.
- The **server** uses [custom authentication] to valide the authenticity of the token.
- The **server** checks if a rune page has the name of the first 8 bytes of the token.

[anonymous authentication]: https://www.firebase.com/docs/web/guide/login/anonymous.html
[custom authentication]: https://www.firebase.com/docs/web/guide/login/custom.html#section-authenticating-clients