This is the user-facing specification for devs to leverage.

#### gates
Where all gates are defined.
* id
    * Must be unique.
* type
    * password
    * pgpKey
    * sshKey
    * tlsCert

#### passwords
Configuration options for a password gate.
* id
    * Must match a password gate defined in the `gates` block.
* length

#### pgpKeys
Configuration options for a PGP gate.
* id
    * Must match a PGP gate defined in the `gates` block.
* name
* address
* email

#### sshKeys
Configuration options for an SSH gate.
* id
    * Must match an SSH gate defined in the `gates` block.

#### tlsCerts
Configuration options for a TLS gate.
* id
    * Must match an TLS gate defined in the `gates` block.
* hostname

# Example MVP YAML
```yaml
gates:
  - id: DBPass
    type: password
  - id: MyPGPKey
    type: pgpKey
  - id: MySSHKey
    type: sshKey
  - id: MyTLSCert
    type: tlsCert

passwords:
  - id: DBPass
    length: 64

pgpKeys:
  - id: MyPGPKey
    name: Riley
    address: 123 Fake St.
    email: g8@gmail.com

sshKeys:
  - id: MySSHKey

tlsCerts:
  - id: MyTLSCert
    hostname: "g8.com"
```

