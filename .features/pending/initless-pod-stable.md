Description: Init-less pod mode is no longer beta
Authors: [Alan Clucas](https://github.com/Joibel)
Component: General
Issues: 16154

The `initlessPod` mode in the workflow controller ConfigMap is now stable.
It is still off by default, so you don't need to change your configuration.
To use it, set `initlessPod.enabled: true`.
