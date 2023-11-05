This is the user-facing specification for devs to leverage.

#### passwords
Configuration options for a password gate.
* id
* length

#### pgpKeys
Configuration options for a PGP gate.
* id
* name
* address
* email

#### sshKeys
Configuration options for an SSH gate.
* id

#### tlsCerts
Configuration options for a TLS gate.
* id
* hostname

# Example MVP YAML
```yaml
passwords:
  - id: MyPass
    length: 64

pgpKeys:
  - id: MyPGPKey
    name: Riley
    address: 123 Fake St.
    email: g8s@gmail.com

sshKeys:
  - id: MySSHKey

tlsCerts:
  - id: MyTLSCert
    hostname: "g8s.com"
```

