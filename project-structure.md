### repositories structure

GridGo platform will be divided into 4 main repositories:

- gridgo/gridgo-commons: Commonly used entities and utilities
- gridgo/gridgo-configuration: Configuration-related projects, including framework and implementations
- gridgo/gridgo-connector: Connector-related projects, including framework and implementations
- gridgo/gridgo-core: The main GridGo platform, which combine all other projects to build distributed system

All repositories will be independently developed and used with minimal dependencies to the others. Their version also don't need to be matched.

### maven structure