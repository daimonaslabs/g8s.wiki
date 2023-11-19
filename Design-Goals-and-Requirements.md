Welcome to the g8 wiki!

This page is here to explain the problem flow that this tool aims to solve as well as the minimum viable goals and requirements in terms of functionality that it hopes to achieve in order to solve those problems.

# Problem Description
Platform engineers often have to install apps into clusters manually, whether it be part of a bootstrap process in production or locally in a dev environment just to try it out. But before you get to the `helm install`, there are always prerequisite steps that must be done first, often (but not exclusively) consisting of steps like:

    * `kubectl create namespace`
    * `kubectl create secret tls ...` if you already have a cert, or a bunch of `openssl` commands first if you don't!
    * creating and/or inserting passwords, tokens, or other kinds of keys into the values file

Then you can try the `helm install` and see if it works. This example may not seem like much, but some apps may have more complicated steps to be done first, and being a manual process means it is inherently susceptible to human error. Wouldn't it be nice to have a way to capture those prerequisite steps in a declarative manner that can be executed in one command, as opposed to capturing it in a bash script, CI engine, or just having to RTFM?

# Goal
Create a tool which defines manual steps that commonly precede application deployments in a declarative way, so that apps can be truly deployed with a single command after all said steps are defined once.

# MVP Goals
1. Create and implement a specification which defines and executes some common manual prerequisite steps which apps depend on for deployment
2. Make this easy to integrate with Helm

# Technical Requirements
1. Written in Go
2. K8s-native
3. Single configuration file to specify what steps need to be done
4. Integrate with Helm and leverage its features as-is

# Long-term Vision Goals
1. Create generic type so platform engineers can define their own prerequisite steps
2. Allow creation of a root module which all others inherit
3. Make it easy for devs / apps to discover and reuse these steps or the output from them