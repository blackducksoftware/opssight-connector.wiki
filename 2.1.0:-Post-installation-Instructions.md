# Post-installation Instructions

After setting up Black Duck:
- you may want to modify the default password.
- you may also want to expose your Black Duck UI to the external world.

If doing the latter, you should do the former for security purposes.

# Update the default password secrets

After installing protoform, you can modify the default `blackduck-secret` and `blackduck-certificate` in the namespaces where the `blackduck-operator` is running, these  values which are used to generate new Black Duck instances.  Newly created Black Duck instances will use these credentials.  

- Old instances which use leverage default federation automation should either get their passwords updated manually (by you), or else, they wont be able to participate in the federation features of OpsSight 2.1.0.  
- Note that in OpsSight 2.1.0, there aren't a significant amount of federation features, so this is not a huge issue.  However, in future (3.0) OpsSight releases, federation of the Black Duck product will be an increasingly important feature in OpsSight.
