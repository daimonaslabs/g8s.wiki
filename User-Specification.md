This is the specification for users to leverage.

#### namespace
* name

#### passwords
* name
* length

#### tlsCerts
* name
* hostname

#### tlsCAs
* name
* hostname

# Example MVP YAML
```yaml
namespace:
  - name: my-namespace

passwords:
  - name: MyPass
    length: 64

tlsCerts:
  - name: MyTLSCert
    hostname: "g8s.com"

tlsCAs:
  - name: MyTLSCA
    hostname: "g8s.com"
```

# Future types?
#### pgpKeys
* name
* entityname
* address
* email

#### sshKeys
* name