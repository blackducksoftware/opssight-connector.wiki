# Prerequisites

- The ability to provision a linux cloud or compute infrastructure which runs docker containers and has at least an allocatable 32GB of memory and 16 cores.

- The ability to expose the hub so that it can be connected to from your OpsSight cluster.

- The ability to connect to the blackduck on premise KB and registration servers (this may require an external internet proxy for air-gapped data centers).

# Installation of the hub

Opsite comes bundled with hub orchestration YAML files, which come from https://github.com/blackducksoftware/hub , with customizations for higher memory and CPU requirements that Opsight requires.

The README.md file in your `install/hub/` directory, from this repository, has concise directions to quickly get up and running with the hub.