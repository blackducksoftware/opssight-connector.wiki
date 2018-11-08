# Prerequisites

- The ability to provision a Linux cloud or compute infrastructure that runs Docker containers and has at least an allocatable 32GB of memory and 16 cores

- The ability to expose the Hub so that it can be connected to from your OpsSight cluster

- The ability to connect to the Black Duck KB (KnowledgeBase) and registration servers (this may require an external internet proxy for air-gapped data centers)

# Installation of the Hub

OpsSight comes bundled with Hub orchestration YAML files, which come from https://github.com/blackducksoftware/hub with customizations for OpsSight's higher memory and CPU requirements.

This repository contains a README.md file in your `install/hub/` directory. It contains concise directions to quickly get up and running with the Hub.