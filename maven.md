# Maven

## archetype

```
mvn -B archetype:generate \
  -DarchetypeGroupId=org.apache.flink \
  -DarchetypeArtifactId=flink-quickstart-java \
  -DarchetypeVersion=1.18.1 \
  -DgroupId=com.example \
  -DartifactId=test \
  -Dversion=0.0.1-SNAPSHOT \
  -Dpackage=com.example.test \
  -DarchetypeCatalog=internal
```

## Features

### Parallel builds

References:

* https://cwiki.apache.org/confluence/display/MAVEN/Parallel+builds+in+Maven+3

### optional dependencies

* https://maven.apache.org/guides/introduction/introduction-to-optional-and-excludes-dependencies.html
* https://www.baeldung.com/maven-optional-dependency
* https://stackoverflow.com/questions/40393098/when-to-use-optional-dependencies-and-when-to-use-provided-scope




