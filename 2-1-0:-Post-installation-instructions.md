# Post installation instructions

After setting up your hub:
- you may want to modify the default password.
- you may also want to expose your hub to the external world.

If doing the latter, You usually will want to do the former for security purposes.

# Update the default password secrets

After installing protoform, you can modify the default `blackduck-secret` and `blackduck-certificate` in the namespaces where the `blackduck-operator` is running, these  values which are used to generate new blackduck instances.  Newly created hubs will use these credentials.  

- Old hubs which use leverage default federation automation should either get their passwords updated manually (by you), or else, they wont bbe able to participate in the federation features of opssight 2.1.0.  
- Note that in 2.1.0, there aren't a significant amount of federation features, so this is not a huge issue.  However, in future (3.0) OpsSight releases, federation of the blackduck product will be an increasingly important feature in OpsSight.
