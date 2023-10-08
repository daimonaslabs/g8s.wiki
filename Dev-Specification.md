This is the user-facing specification for devs to leverage.

#### Secrets
Some kind of sensitive key that is used for some kind of authentication.
* Type
    * Password
    * PGP
        * Name
        * Address
        * Email
    * SSH
    * TLS
        * Hostname


# Example MVP YAML
```yaml
secrets:
  - id: DBPass
    type: password
  - id: MyPGPKey
    type: pgp

pgp:
  - id: MyPGPKey
    name: Riley
    address: 123 Fake St.
    email: g8@gmail.com

password:
  - id: DBPass
    length: 64
```

