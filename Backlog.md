### To reach MVP:
1. Mirror backend Secrets into other namespaces based on the rules in Allowlist
2. Leverage `corev1.SecretType` (use existing where it makes sense or create custom ones)
3. Two-step install script:
    1. Install controller
    2. Install webhook
4. Testing setup which works anywhere (WSL or Linux)

### After MVP (unordered):
- Add `Validity` field for each g8s type and implement logic to automatically rotate 15 days before expiration
    - NotBefore
    - NotAfter