This is the technical specification for K8s objects.

#### Login
```
- username: string
- password:
    length: int
    characterset: string
```

#### SSHKey
```
- bitsize: int # only used if keytype == 'rsa'
- keytype: string # one of 'rsa' or 'ed25519'
- passphrase:
    length: int
    characterset: string
```

# Future types?
#### TLSCert
```
- name
- hostname
```

#### TLSCA
```
- name
- hostname
```

#### PGPKey
```
- name
- entityname
- address
- email
```