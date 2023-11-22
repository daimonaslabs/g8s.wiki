This is the specification for users to leverage.

#### namespace
* name

#### passwords
* name
* length

#### pgpKeys
* name
* entityname
* address
* email

#### sshKeys
* name

# Example MVP YAML
```yaml
namespace:
  - name: my-namespace

passwords:
  - name: MyPass
    length: 64

pgpKeys:
  - name: MyPGPKey
    entityname: "Riley"
    address: "123 Fake St"
    email: g8s@gmail.com

sshKeys:
  - name: MySSHKey
```

# Future types?
#### tlsCerts
* name
* hostname

#### tlsCAs
* name
* hostname