Welcome to the g8 wiki!

This page is here to explain the problem flow that this tool aims to solve as well as the minimum viable goals and requirements in terms of functionality that it hopes to achieve in order to solve those problems.

# Problem Flow
1. Many apps require manual, imperative steps to be taken before deployment

    Dev: "My app needs a TLS cert"

2. Platform engineers build opinions into their platform 

    PE: "We installed cert-manager to help generate TLS certs"

3. How to properly leverage these opinions is not obvious to the devs deploying apps to the cluster

    Dev: "Ok so how do I use it to get my cert?"

4. Platform engineer comes up with some mix of process, hacks, and/or documentation to explain to devs how to properly leverage all the features he lovingly baked into the cluster to help them

    PE: "I made a wiki page to explain our app onboarding process, we also have an example Chart with some standard values and templates you'll need to use in your own Chart, message me if you have any other questions" [there's always other questions]

5. Hokey mixes of process, hacks, and/or documentation increase frustration over time

    PE: "I've just closed on a farm in the countryside, this is my two-weeks notice"

**Problem Summary**: Platform engineering is currently a mess of manual processes and awkward shimming to successfully integrate the platform, the apps, and the opinions created to bridge the gap between the two.

# MVP Solution Goals
1. Create and implement a specification for devs to define some common manual prerequisite steps their apps need handled for them
2. Make this easy to integrate with Helm

# Technical Requirements
1. Written in Go
2. K8s-native
3. Single configuration file for devs to specify what steps need to be done
4. Integrate with Helm and leverage its features as-is

# Long-term Vision Goals
1. Create modular plugin framework so PEs can configure how different steps are solved and define their own
    * Allow creation of root module which all others inherit
2. Make it easy for devs / apps to discover and use these opinions