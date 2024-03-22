- Add `Validity` field for each g8s type and implement logic to automatically rotate 15 days before expiration
    - NotBefore
    - NotAfter
- Two-step install script:
    1. Install controller
    2. Install webhook
- Testing setup which works anywhere (WSL or Linux)