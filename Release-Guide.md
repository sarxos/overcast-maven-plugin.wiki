# Release Guide

It's very simple.

Prepare release (use your own GPG to sign artifacts):

```plain
$ mvn release:prepare -P release
```

And perform it:

```plain
$ mvn release:perform -P release
```

Et voilà, it's done. now you can follow to Nexus to perform staging.