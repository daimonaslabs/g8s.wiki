This is the technical specification for K8s objects.
## User-facing types
### Login
```
- username: string
- password:
    length: int
    characterSet: string
```

### SelfSignedTLSBundle
```
- appName: string
- sans:
  - string
```

### SSHKeyPair
```
- bitSize: int # only used if keytype == 'rsa'
- keyType: string # one of 'rsa' or 'ed25519'
```

#### Backing types
* Secret to store value
* Secret to store history

## Admin-facing types
### Allowlist
```
logins:
  - name: root
    targets:
      - namespace: my-app
        selector:
          matchLabels:
            app: my-app
        containers:
          - one
selfsignedtlsbundles:
  ...
sshkeypairs:
  ...
```

# Future types?
#### Generic
```
- data
```

#### PGPKey
```
- name
- entityName
- address
- email
```

#### APIKey
```
- keyName
- serviceName
```