## Dynamic data

Dynamic data represents data that is likely to change often. This kind of data is directly manipulated and cached on the frontend.
It is stored using a *BAAS* like **FIrebase**.

### Duel

Field             | Type
------------------|------------------------------
**id**            | `number`
**creator**       | `[User]`
**target**        | `[User]`
**mode**          | `[Mode]`
**created_on**    | `number`
**resolved_on**   | `number`
**duration**      | `number`
**status**        | `completed|refused|pending`
**winner**        | `creator|target|exaequo|null`

### Score

Field             | Type
------------------|----------
**rule**          | `[Rule]`
**value**         | `number`
**decisive**      | `boolean`

### Summoner

Field             | Type
------------------|---------
**id**            | `number`
**name**          | `string`
**visual**        | `string`

### User

Field             | Type
------------------|-------------
**id**            | `number`
**email**         | `string`
**password_hash** | `string`
**summoner**      | `[Summoner]`

## Static data

Static data is typically definitions of enumarations used by the app. They are fetch each time the app is deployed.

### Champion

Field             | Type
------------------|-------------
**id**            | `number`
**name**          | `string`
**visual**        | `string`

### Item

Field             | Type
------------------|-------------
**id**            | `number`
**name**          | `string`
**visual**        | `string`

### Mode

Field             | Type
------------------|-------------
**id**            | `string`
**name**          | `string`
**rules**         | `Rule[]`
**restrictions**  | `Restriction[]`

### Restriction

Field             | Type
------------------|-------------
**id**            | `string`
**name**          | `string`
**values**        | `array`

### Role

Field             | Type
------------------|-------------
**id**            | `string`
**name**          | `string`

### Rule

Field             | Type
------------------|-------------
**id**            | `string`
**name**          | `string`
**values**        | `array`