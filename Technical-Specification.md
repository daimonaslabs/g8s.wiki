This is the technical specification for K8s objects.
## User-facing types
### Login
```
- username: string
- password:
    length: int
    characterset: string
```

### SSHKey
```
- bitsize: int # only used if keytype == 'rsa'
- keytype: string # one of 'rsa' or 'ed25519'
```

#### Backing types
* Secret to store value
* Secret to store history
* ClusterRole for binding to a ServiceAccount on admission

## Admin-facing types
### Allowlist
```
---
gate1:
  - namespaces:
      test:
        - kind: deployment
          name: name1
          containers:
            - one
      other:
        - kind: deployment
          name: name1
          containers:
            - one
gate2:
  ...
```
#### Backing types
* ClusterRoleBinding

#### How it works
- When Allowlist is updated: 
    1. If Gate does not exist, it will create it
    2. If Gate has rules for multiple namespaces, propagate backend Secret to them
- MAW parses Allowlist and uses it as source of truth when determining how to mutate a Pod on creation:
    - Mutation adds new Volume & VolumeMount at `/` because that's the only path guaranteed to exist in every Pod
    - Create ClusterRoleBinding to bind ClusterRole to ServiceAccount defined in Pod Spec

# Future types?
#### ExistingSecret
```
- name
- namespace
```

#### Hostname
```
- hostname
```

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