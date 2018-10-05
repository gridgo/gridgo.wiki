All project in this repos use maven as dependencies resolver and build tool (some pom.xml may include ant scripts for custom task). So, every IDE which support maven project can be used. 

For the best support from platform, we decide to use newest java11. So that your machine should have jdk-11 installed. Recommend vendor is Oracle. 

Recommended IDE is eclipse (version support java 11, of course). Newest version at time this document created is Eclipse 2018-09.

Format: 
1. using soft tab with length 4 (which is default in eclipse).
2. maximum line width should be 120.
3. the other formats are using eclipse default.

To make sure your IDE have correct formatter, checkout git then import as maven project, wait for all initial task to be completed, select 1 project (gridgo-bean .e.g) right click and select sources > format. after that, if the git indicate files changed, you should discard change then take a look at the java formatter settings (Preferences > java > editor > formatter).