**Great!**

You've got Opssight up and running, and it appears to be scanning containers.

What should you do now? 

Make sure you have a threat remediation policy in place.  Blackduck support can help you with some ideas, talk to your administrators as well.  From time to time, you'll also want to check on the status and health of the Opssight product by looking at the metrics being produced.  If you're in a pinch and you feel like a container is unhealthy, you can restart it, but you shouldn't really need to do this very often at all.  If you feel like you something is off, contact support.

That said, assuming you have a healthy running system, you should periodically be able to inspect pod modifications made by Opssight, using `kubectl` or `oc` (with namespace modifiers as needed), like so:

`kubectl get pod <pod name> -o yaml`.

In particular, you will find that once a pod has been scanned, there will be annotations for its vulnerabilities, i.e. ...