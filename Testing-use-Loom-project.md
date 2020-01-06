# If possibile, i would like to use new fiber flavour in jdk 14:
* download latest loom enabled jdk (14) https://jdk.java.net/loom/
* try to create a big loop to generate 1ML of request to our website.
* found interesting code on: https://github.com/forax/loom-fiber
* loom mailing list: https://mail.openjdk.java.net/pipermail/loom-dev/2020-January/thread.html#945
* jdk 14 api - https://download.java.net/java/early_access/loom/docs/api

# Should be interesting to create docker image with jdk14-loom on docker alpine image:
* https://dev.to/l1x/small-alpine-linux-containers-with-java-13-63c