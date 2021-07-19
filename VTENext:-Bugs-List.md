Welcome to the mavencrm wiki!


documenting list of identified bugs in here

- changing the default table_prefix in the configuration breaks the installation. Root cause is : DatabaseSchema.xml includes hard coded table names using `vte` as the prefix. Though the entire codebase uses the configuration, but the installation does not. Fix would possibly be in the installation loader for xml file only by either replacing a prefix with the configuration, or ideally remove the prefix from the databaseschema.xml file and use the configuration only. Fix should be injected in the xml loader in PearDatabase.php