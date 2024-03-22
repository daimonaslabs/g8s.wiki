- Add `Validity` field for each g8s type and implement logic to automatically rotate 15 days before expiration
    - NotBefore
    - NotAfter
- Leverage `corev1.SecretType`s (use existing where it makes sense or create custom ones)
- Two-step install script:
    1. Install controller
    2. Install webhook
- Testing setup which works anywhere (WSL or Linux)