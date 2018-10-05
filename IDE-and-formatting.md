### general guidelines

All projects and sub-projects in this repo will use maven as dependencies resolver and build tool (some pom.xml may include ant scripts for custom task). Thus any IDE which supports maven project can be used.

For the best support from platform, we have decided to use the newest Java 11. Your machine should have jdk-11 installed. The recommended vendor is Oracle. 

The recommended IDE is Eclipse (the version which supports Java 11, of course). The newest version at the time this document was created is Eclipse 2018-09.

### format

1. Using soft tab with length 4 (which is default in eclipse).
2. Maximum line width should be 120.
3. Other formats will use eclipse default settings.

To make sure your IDE have correct formatter, checkout git then import as maven project, wait for all initial task to be completed, select 1 project (gridgo-bean .e.g) right click and select Sources > Format. After that, if the git indicates that there are files changed, you should discard change then take a look at the Java formatter settings (Preferences > Java > Editor > Formatter).