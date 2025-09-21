Welcome to the chatroom-enterprise wiki!
Welcome to the chatroom-enterprise wiki!
**only Chinese**

欢迎！

## API
**目前仅适用于0.1.0**
- `GET /` 会返回一个 `Hello Pdnode`
- `ANY /healthy` 正常情况下返回 `{"status":"HEALTHY"}`
- `POST /users/login` 参数：`Password*`, `Email*`。返回：`status` `token`
- `POST /users/register` 参数：`Password*`, `Email*`。返回：`status` `user` `token`

## 状态码
**目前仅适用于0.1.0**

这些非常的简单，就不多说了。

```ts
export enum APP_CODES {
    HEALTY = "HEALTY",
    USER_CREATE = "USER_CREATE",
    NOT_JSON = "NOT_JSON",
    NO_EMAIL_OR_PASSWORD = "NO_EMAIL_OR_PASSWORD",
    EMAIL_FORMAT = "EMAIL_FORMAT",
    EMAIL_EXISTS = "EMAIL_EXISTS",
    USER_ERROR = "USER_ERROR",
    AUTH_FAILED = "AUTH_FAILED",
    AUTH_SUCCESS = "AUTH_SUCCESS",
}

```