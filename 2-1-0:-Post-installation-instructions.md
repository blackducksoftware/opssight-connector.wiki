# Post installation instructions

After setting up your hub:
- you may want to modify the default password.
- you may also want to expose your hub to the external world.

If doing the latter, You usually will want to do the former for security purposes.

# Update the default password secrets

After installing protoform, you can modify the default `blackduck-secret` and `blackduck-certificate` in the namespaces where the `blackduck-operator` is running, these  values which are used to generate new blackduck instances.  