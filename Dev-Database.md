Database in Android is primitiv, simple but need much boilerplate code especially with content providers. For that issue comes the framework RoboCoP which generates all boilerplate database handling for you.

Module: GenerateDatabaseContent

## Modify the database schema

How to write database schema specifications for RoboCoP read README.MD at https://github.com/mediarain/RoboCoP

1. remove content of `AndroidSample/src/gen`
* specify your new database schema at `GenerateDatabaseContent/schema`
* generate new database classes with `GenerateDatabaseContent:contentProviderGen` 
