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

## Skills

References:

* https://cwiki.apache.org/confluence/display/MAVEN/Parallel+builds+in+Maven+3
