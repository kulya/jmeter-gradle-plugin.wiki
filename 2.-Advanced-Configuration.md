#Advanced Configuration
##jmeter Plugins

To use extra jmeter-plugins, they need to be included in the dependencies section, as well as explicitly called out in the `jmeterPluginJars` property. Here is an example using jmeter plugins:

    apply plugin: 'jmeter'
    buildscript {
        ext {
            pluginsVersion = "1.2.1"
        }
        repositories {
            mavenCentral()
        }
        dependencies {
            classpath "com.github.kulya:jmeter-gradle-plugin:1.3.4-2.13"
            classpath "org.codehaus.groovy:groovy-all:2.4.3"
            classpath group: 'kg.apc', name: 'jmeter-plugins-standard', version: pluginsVersion
            classpath group: 'kg.apc', name: 'jmeter-plugins-common', version: pluginsVersion
            classpath group: 'kg.apc', name: 'jmeter-plugins-extras', version: pluginsVersion
            classpath group: 'kg.apc', name: 'jmeter-plugins-extras-libs', version: pluginsVersion
            classpath group: 'kg.apc', name: 'jmeter-plugins-webdriver', version: pluginsVersion
        }
    }
    jmeterEditor.configure {
        maxHeapSize = "1200M"
        jmeterPluginJars = ["groovy-all",
                            "jmeter-plugins-standard",
                            "jmeter-plugins-common",
                            "jmeter-plugins-extras",
                            "jmeter-plugins-extras-libs", 
                            "jmeter-plugins-webdriver"]
    }


##additional java libraries
##changing jvm parameters
##proxy configuration

##All Customizable Properties
Standard Jmeter properties can be passed to this plugin with these Gradle properties:



| Property                  | Description                                                                                                                                                    |
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| srcDir                    | Directory with JMeter test files if you want include them all without strict order [ `$project.dir/src/test/jmeter` by default ]                               |
| includes                  | JMeter files that you want to include at build                                                                                                                 |
| excludes                  | JMeter files that you want to exclude from build                                                                                                               |
| jmeterTestFiles           | List of JMeter test files (overrides srcDir)                                                                                                                   |
| reportDir                 | Directory where you want to store your reports [ `$project.buildDir/jmeter-report` by default ]                                                                |
| enableReports             | Enable/Disable report generation [ true by default ]                                                                                                           |
| jmeterIgnoreFailure       | Ignore JMeter failures [ false by default ]                                                                                                                    |
| jmeterIgnoreError         | Ignore JMeter errors [ false by default ]                                                                                                                      |
| reportPostfix             | Postfix that you want to use at report file [ `-report.html` by default ]                                                                                      |
| reportXslt                | Report XSLT location, if you want to use custom transformation                                                                                                 |
| jmeterPropertyFile        | alternate properties file to be used with the -p jmeter option [ `srcDir/jmeter.properties` by default]                                                        |
| jmeterUserProperties      | List of JMeter user properties                                                                                                                                 |
| maxHeapSize               | Max heap size for jmeter process by default set to 512M. Support any walue that -Xmx property support                                                          |
| jmeterPluginJars          | specify plugin Jar files by module name; for example: ["groovy-all","jmeter-plugins.*"]. also requires adding matching dependency in the project dependencies. |
| jmeterEditFile            | JMeter file that you want to edit. This is used for jmeterEditor Task                                                                                          |
| jmeterUserPropertiesFiles | List of user properties files                                                                                                                                  |
