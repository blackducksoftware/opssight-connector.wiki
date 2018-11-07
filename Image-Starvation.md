# Image Starvation

OpsSight 2.0.2 and later prevent starvation (a cessation of scanning that occurs when all scanner containers are blocked trying to pull an image) through manipulation of its priority queue.  As such, you should never see a scanning deadlock with OpsSight 2.0.2 or later.  The information below is provided for historical interest, and also, to educate how an inability to pull images can manifest itself in OpsSight metrics.

## Issues with latency and unscanned images

If you look at the far left, you'll see what scan starvation looks like: A single image continually is queued for scanning, and fails.

![](https://github.com/blackducksoftware/opssight-connector/blob/master/docs/images/starvation.png)

After applying one or more of the workarounds below, you will see a metrics story which looks like what is on the right side: Scan throughput again goes back up.  

## Workarounds

- One way to prevent starvation is to make sure your "image getter" is capable of pulling all images, or simply introducing another image getter to the system.
- OpsSight tries to pull from registries, to decrease the amount of privileged containers needed on your cluster.  However, if you don't mind having more scanner pods (note that each one is privileged, so for some this is a security concern), then another way to prevent starvation is to increase the number of scanners you have: That way, any images from pods that are *already* local to your system will be docker *GET*table, even though they may not pull from the Registry.

### The simplest workaround to starvation explained, step by step

- Decrease the number of scanner pods to 0.
- Use the Perceptor API to set the number of concurrent scans to a high number (i.e. 8 or so, if you started at 2)
- Increase the number of scanner pods to match the number of total nodes in your cluster.

This will result in (1) a lot of different pods, running in different places and (2) increasing the total amount of doable work to a larger amount than the amount of high priority, undoable work.

### The correct workaround for starvation: Fix your image pulls

See [[Debugging Image Pull Failures]] for documentation on how to fix config map image pull credentials as needed, in situations where some images are not pullable by OpsSight.  If there are still some images which are not pullable, you may need to increase the number of scanner pods you have, as a workaround to the fact that the priority queue can block.