# Introduction to Containers

This repository contains the material for a simple introduction to containers.

It uses a system with the following components:

* A simple OpenID Identity Server.
* A REST Service that requires a token form the Identity Service to Call it.
* An MVC Client that uses the Identity Server to provice authetication for secure parts of the site, and uses the user's token to call the REST service.

[Running the unaltered app](https://github.com/blindjustis/ContainerTutorial/wiki/Running-the-Un-Altered-App)

None of the actual implementation is of interest. It will not be edited to support Docker or Kubernetes.
However, the following two features are already in place that are used:
1) The components load an optional configuration file from `SharedConfig/ExtraConfig.json`
2) The MVCClient project (the MVC app) is aware of proxy headers.

The tutorial has 3 parts:

1) [Introduction to Docker](https://github.com/blindjustis/ContainerTutorial/wiki/Introduction-to-Docker)
2) Introduction to Kubernetes (not yet available)
3) Introduction to Azure Kubernetes Services (AKS) (not yet available)

Each branch in the repository coresponds with a part of the tutorial.

the master branch has the intial application before any config is added for docker / kubernetes etc.
