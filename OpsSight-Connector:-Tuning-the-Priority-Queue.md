# OpsSight 2.0.2+ Connector has a Priority Queue for images, and making image annotation 'real time'.


## Real time image annotation

For fast annotation of scanned pods/images, you can change the OpsSight's polling interval (i.e. the rate at which the Perceiver components talk to Perceptor).  To do this, modify the `AnnotationIntervalSeconds` parameter to the desired amount (i.e. 5 seconds).
```
{"PerceptorHost": "opssight-core","PerceptorPort": "3001","AnnotationIntervalSeconds": "30","DumpIntervalMinutes": "30","Port": "3002","LogLevel": "info"}
```

and then restart your OpsSight pods.

## Tuning the priority queue

This is a nice way to prioritize pods (running) vs. theoretical threats in your cluster (images in a registry that are unpullable).

However, like any non-random work queue, it comes at a cost: Starvation scenarios can lead to a situation where, if there are 10 concurrent scans, and (n+1...n+10) are unpullable, you may wind up *starving* the hub of work!

If you look at the far left, you'll see what this looks like: A single image continually is queued for scanning, and fails.

![](https://github.com/blackducksoftware/opssight-connector/blob/master/docs/images/starvation.png)

After applying one or more of the workarounds below, you will see a metrics story which looks like what is on the right side: Scan throughput again goes back up.  

## Workarounds (Note again, priority queue tuning won't be required after 2.0.2.)

- One way to prevent starvation is to make sure your "image getter" is capable of pulling all images, or simply introducing another image getter to the system.
- OpsSight 2X versions try to pull from registries, to decrease the amount of privileged containers needed on your cluster.  However, if you don't mind having more scanner pods (note that each one is privileged, so for some this is a security concern), then another way to prevent starvation is to increase the amount of scanners you have: That way, any images from pods that are *already* local to your system will be docker *GET*table, even though they may not pull from the Registry.

### The simplest workaround to starvation explained, step by step

- Decrease the number of scanner pods to 0.
- Use the Perceptor API to set the number of concurrent scans to a high number (i.e. 8 or so, if you started at 2)
- Increase the number of scanner pods to match the number of total nodes in your cluster.

This will result in (1) a lot of different pods, running in different places and (2) increasing the total amount of doable work to a larger amount than the amount of high priority, undoable work.

### The correct workaround for starvation: Fix your image pulls :)

See https://github.com/blackducksoftware/opssight-connector/wiki/Debugging-image-pull-failures for documentation on how to fix config map image pull credentials as needed, in situations where some images are not pullable by OpsSight.  If there are still some images which are not pullable, you may need to increase the number of scanner pods you have, as a workaround to the fact that, in OpsSight 2.0.2, the priority queue can block.