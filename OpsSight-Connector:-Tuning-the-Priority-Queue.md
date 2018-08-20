# OpsSight 2.0.2+ Connector has a Priority Queue for images.

This is a nice way to prioritize pods (running) vs. theoretical threats in your cluster (images in a registry that are unpullable).

However, like any non-random work queue, it comes at a cost: Starvation scenarios can lead to a situation where, if there are 10 concurrent scans, and (n+1...n+10) are unpullable, you may wind up *starving* the hub of work!

If you look at the far left, you'll see what this looks like: A single image continually is queued for scanning, and fails.

![](https://github.com/blackducksoftware/opssight-connector/blob/master/docs/images/starvation.png)

After applying one or more of the workarounds below, you will see a metrics story which looks like what is on the right side: Scan throughput again goes back up.  

## Workarounds (Note again, priority queue tuning won't be required after 2.0.2.

- One way to prevent starvation is to make sure your "image getter" is capable of pulling all images, or simply introducing another image getter to the system.
- OpsSight 2X versions try to pull from registries, to decrease the amount of privileged containers needed on your cluster.  However, if you don't mind having more scanner pods (note that each one is privileged, so for some this is a security concern), then another way to prevent starvation is to increase the amount of scanners you have: That way, any images from pods that are *already* local to your system will be docker *GET*table, even though they may not pull from the Registry.

### The simplest workaround to starvation explained, step by step

- Modify your config map for perceptor to allow a large number of concurrent scans (i.e. 8 or so, if you started at 2)
- Decrease the number of scanner pods to 0.
- Restart Perceptor
- Increase the number of scanner pods to match the number of total nodes in your cluster.

This will result in (1) alot of different pods, running in different places and (2) increasing the total amount of do'able work to a larger amount then the amount of high priority, undoable work.

# In OpsSight 3.0, we will introduce 'Aging' to the priority queue.

The ability to queue pods over images is important, but introducing a non-random scan queue can lead to starvation if certain work items keep getting retried.

By de-prioritizing an image over time, we prevent permanant starvation in situations where images are unpullable, or unscannable.

Aging is traditional Scheduling Algorithmic technique which prevents the long term starvation of work, which is undoable.  Ageing involves removing scheduled work units which are undoable, or at least de-prioritizing them over time, so that starvation is a temporary, rather then long term aspect of a system. 