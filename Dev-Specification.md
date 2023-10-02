This is the user-facing specification for devs to leverage.

#### Secrets
Some kind of sensitive key that is used for some kind of authentication.
* Type
    * Password
    * PGP
    * SSH
    * TLS


# Example MVP YAML
```yaml
secrets:
  - type: password
  - type: tls
```

