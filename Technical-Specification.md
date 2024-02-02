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
gates:
  - name: "mygate"
    users:
      - $namespace1
        - kind: $kind (deployment, statefulset, daemonset)
          name: $name
```
#### Backing types
* MutatingAdmissionWebhook to mutate Pod spec and inject values as env vars
* ClusterRoleBinding to bind ClusterRole to ServiceAccount

# Future types?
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