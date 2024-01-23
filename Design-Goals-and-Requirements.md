# Problem Description
Apps often have prerequisite steps that must be done before they can be deployed, with one of the most common ones being to create a Secret containing a password, token, certificate, or other type of credential that it can use to talk to some other service that it depends on. Often times app owners don't really care what these secrets are, just that they exist so the app can run. This project aims to make this process a little easier, to be able to declaratively manage these steps such that they can be "deployed" just like the app is, with the ultimate goal of making the app able to be deployed in one step.

# Goal
Make a tool which creates the kind of Secret objects that commonly precede application deployments in a declarative way and stores them in the cluster.

# MVP Goals
1. Create and implement a specification which defines and executes some common secret creation prerequisite steps which apps depend on for deployment ("generators for gates"):
    - Passwords
    - SSH Keys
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