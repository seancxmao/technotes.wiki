# Coding

## Code style

### google-java-format

the argument you're providing is really just a personal preference, not an objective claim about what leads to readability or tidiness. And that preference is not generally shared by Googlers. Increased indentation leads to more artificial line-wraps, and Google's decision early on was that this does more harm than good. That decision has been stable for almost 20 years.

If you want the [AOSP style guide](https://source.android.com/setup/contribute/code-style), which uses 4 spaces, then use

```
spotless {
    java {
        googleJavaFormat.aosp()
    }
}
```


References:

* https://github.com/google/google-java-format/issues/378
* https://github.com/google/google-java-format/issues/444
* [How to set indent from 2(default) to 4 by spotless](https://github.com/google/google-java-format/issues/525)
* https://source.android.com/docs/setup/contribute/code-style
* https://source.android.com/docs/setup/contribute/respectful-code

## Doc style

### Word

* https://developers.google.com/style/word-list#master
* https://developers.google.com/style/word-list#slave

## Flink

Flink uses [Spotless](https://github.com/diffplug/spotless/tree/main/plugin-maven) together with [google-java-format](https://github.com/google/google-java-format) to format the Java code. For Scala, it uses Spotless with [scalafmt](https://scalameta.org/scalafmt/).

* https://flink.apache.org/how-to-contribute/overview/
* https://flink.apache.org/how-to-contribute/code-style-and-quality-formatting/
* https://nightlies.apache.org/flink/flink-docs-stable/docs/flinkdev/ide_setup/


## Spark

Please follow the style of the existing codebase.

* For Python code, Apache Spark follows [PEP 8](http://legacy.python.org/dev/peps/pep-0008/) with one exception: lines can be up to 100 characters in length, not 79.
* For R code, Apache Spark follows [Google’s R Style Guide](https://google.github.io/styleguide/Rguide.xml) with three exceptions: lines can be up to 100 characters in length, not 80, there is no limit on function name but it has a initial lower case latter and S4 objects/methods are allowed.
* For Java code, Apache Spark follows [Oracle’s Java code conventions](http://www.oracle.com/technetwork/java/codeconvtoc-136057.html) and Scala guidelines below. The latter is preferred.
* For Scala code, Apache Spark follows the official [Scala style guide](http://docs.scala-lang.org/style/) and [Databricks Scala guide](https://github.com/databricks/scala-style-guide). The latter is preferred. To format Scala code, run ./dev/scalafmt prior to submitting a PR.

References:

* https://spark.apache.org/contributing.html
