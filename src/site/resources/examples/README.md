# Wagon Maven Plugin examples

Each directory is a small Maven project that uses the plugin. No build runs them: they need the
servers their POMs name. To try one, build the plugin, then run Maven in the example's directory with
the goals in its `goals.txt`, passing the plugin version you want, for example
`mvn -Dversion=3.2.2-SNAPSHOT <goals>`.
