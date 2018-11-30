## Introduction

This page describes how to grab the OpsSight images and push them into a secure registry.

First, clone the opssight-connector repo:
```
git clone https://github.com/blackducksoftware/opssight-connector
```

In order to push the OpsSight images to your secure registry, you must run:
```
cd download/opssight
./opssight-images.sh --push -r <DOCKER_REGISTRY> -p <DOCKER_PROJECT> -u <DOCKER_USER>
```

Now, the images will be in this directory:
```
download/opssight/opssight-images
```