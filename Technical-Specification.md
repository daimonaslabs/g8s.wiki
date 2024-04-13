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
logins:
  - name: root
    targets:
      - namespace: myapp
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
#### Backing types
* ClusterRoleBinding

#### How it works
- When Allowlist is updated: 
    - If Gate has rules for multiple namespaces, propagate backend Secret to them
- MAW parses Allowlist and uses it as source of truth when determining how to mutate a Pod on creation:
    - Mutation adds new Volume & VolumeMount at `/` because that's the only path guaranteed to exist in every Pod
    - Create ClusterRoleBinding to bind ClusterRole to ServiceAccount defined in Pod Spec

# Future types?
#### PGPKey
```
- name
- entityname
- address
- email
```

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