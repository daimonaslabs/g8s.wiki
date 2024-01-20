# Problem Description
Admins often have to install apps into clusters manually, whether it be part of a bootstrap process in production or locally in a dev environment just to try it out. But before you get to the `helm install`, there are often prerequisite steps that must be done first, with one of the most common ones being to create a Secret containing a password, token, certificate, or other type of credential. When I'm just checking out a new app and just want to get one running locally I don't really care what these secrets are, just that they exist so the app can run and I can start tinkering with the app itself. This project aims to make this process a little easier, to collapse down all prerequisite steps involving Secret creation into declarative two-step process (define then deploy).

# Goal
Make a tool which creates the kind of Secret objects that commonly precede application deployments in a declarative way and stores them in the cluster for me, so that I don't have to remember where I saved a text file or stuck a post-it note.

# MVP Goals
1. Create and implement a specification which defines and executes some common secret creation prerequisite steps which apps depend on for deployment ("generators for gates"):
    - Passwords
    - SSH Keys
2. Mechanism for admins to determine which apps are allowed to access certain values
    - Allowlist
3. Mechanism for apps to gain access to these values
    - Gates:
      - ClusterRole
    Allowlist:
      - MutatingAdmissionWebhook
      - ClusterRoleBinding

# Technical Requirements
1. Written in Go
2. K8s-native

# Long-term Vision/Goals
* Generic/pluggable generator backend, e.g. allow for user input, pull value from Vault, etc
* Generic gate type so admins can define their own
* Make it easy to integrate with Helm for a true 1-step install process
* Allow creation of a root gate which all others inherit