# Problem Description
There are two problems this tool aims to solve:
1. Grant a way for apps owned by devs to gain access to secrets and configurations owned by admins.
2. Automatically generate values for these secrets and configurations and be able to rotate them.

# Goal
It will solve these problems in these ways:
1. Allowlist object describes the logic to be used by the MutatingAdmissionWebhook on Pod admission, i.e. which namespaces Secrets must be mirrored to and which Pods must be mutated (and how) in order to consume the Secret.
2. All API types must be able to generate and rotate their values in the backing Secret object.

# MVP Goals
1. Create and implement a specification which defines and executes some common secret creation prerequisite steps which apps depend on for deployment ("generators for gates"):
    - Passwords
    - SSH Keys
    - SelfSignedTLSBundle
2. Mechanism for admins to determine which apps are allowed to access certain values:
    - Allowlist
3. Mechanism for apps to gain access to these values:
    - Gates:
      - Secret
      - ClusterRole
    - Allowlist:
      - MutatingAdmissionWebhook
      - ClusterRoleBinding

# Technical Requirements
1. Written in Go
2. K8s-native

# Long-term Vision/Goals
* Generic/pluggable generator backend, e.g. allow for user input, existing Secret, pull value from Vault, etc
* Generic gate type so admins can define their own
* Make it easy to integrate with Helm for a true 1-step install process
* Allow creation of a root gate which all others inherit