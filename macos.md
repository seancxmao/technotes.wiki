# macOS

## OS


References:

* https://en.wikipedia.org/wiki/Apple_silicon
* https://en.wikipedia.org/wiki/MacOS
* https://en.wikipedia.org/wiki/Rosetta_(software)

## Brew


References:

* https://nitinmahesh.com/2016/02/15/homebrew-behind-a-proxy/


## Java

```
/usr/libexec/java_home -V
Matching Java Virtual Machines (2):
    11.0.22 (arm64) "Homebrew" - "OpenJDK 11.0.22" /opt/homebrew/Cellar/openjdk@11/11.0.22/libexec/openjdk.jdk/Contents/Home
    1.8.0_402 (arm64) "Azul Systems, Inc." - "Zulu 8.76.0.17" /Library/Java/JavaVirtualMachines/zulu-8.jdk/Contents/Home
/opt/homebrew/Cellar/openjdk@11/11.0.22/libexec/openjdk.jdk/Contents/Home

$ java -version
openjdk version "11.0.22" 2024-01-16
OpenJDK Runtime Environment Homebrew (build 11.0.22+0)
OpenJDK 64-Bit Server VM Homebrew (build 11.0.22+0, mixed mode)

$ export JAVA_HOME=`/usr/libexec/java_home -v 1.8`

$ java -version
openjdk version "1.8.0_402"
OpenJDK Runtime Environment (Zulu 8.76.0.17-CA-macos-aarch64) (build 1.8.0_402-b06)
OpenJDK 64-Bit Server VM (Zulu 8.76.0.17-CA-macos-aarch64) (build 25.402-b06, mixed mode)

$ which java
/usr/bin/java
```

`/usr/bin/java` depends on `JAVA_HOME`.

References:

* https://www.heatware.net/java/top-5-java-distributions/
* https://www.baeldung.com/oracle-jdk-vs-openjdk
* https://medium.com/notes-for-geeks/java-home-and-java-home-on-macos-f246cab643bd
* https://mkyong.com/java/how-to-set-java_home-environment-variable-on-mac-os-x/
* https://erwinschleier.medium.com/install-jdk-8-and-setup-java-home-on-mac-m1-1b0ea243b05a
* https://github.com/jenv/jenv
* https://www.jenv.be/

## Maven

```
brew install maven
```

References:

* https://formulae.brew.sh/formula/maven




