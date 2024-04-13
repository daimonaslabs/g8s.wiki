### To reach MVP:
1. Uninstall script
2. README (GitHub and DockerHub)

### After MVP (unordered):

##### Features
- Add `Validity` field for each g8s type and implement logic to automatically rotate 15 days before expiration
    - NotBefore
    - NotAfter
- Add PGPKey type
- Add Generic type

##### Improvements
- UpdateStatus `ready = false` at beginning of syncHandler, `ready = true` at end after success
- Automatically add `g8s-injection: enabled` label to any namespace referenced in Allowlist