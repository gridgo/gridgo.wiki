### repositories structure

GridGo platform will be divided into 4 main repositories:

- gridgo/gridgo: Master repo contains the main Gridgo platform.
- gridgo/gridgo-commons: Commonly used entities and utilities. Also contains gridgo-base used as parent pom.
- gridgo/gridgo-configuration: Configuration-related projects, including framework and implementations
- gridgo/gridgo-connector: Connector-related projects, including framework and implementations
- gridgo/gridgo-docs: Official documentation of Gridgo


All repositories will be independently developed and used with minimal dependencies to the others. Their version also don't need to be matched.

### maven structure
Every sub-projects in all 4 repos (gridgo, commons, configuration, connector) will extend from gridgo-base which pre-configure the build plugins and some properties.

Under each repo, you see a parent pom (gridgo/gridgo-commons/pom.xml .e.g), and all sub-projects have to extends this parent pom (and parent pom take each sub-project as a module). This structure help CI system to build every repo automatically by calling mvn command in root folder.