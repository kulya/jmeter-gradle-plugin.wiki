#What is this plugin for?
If you use gradle as your build tool, this plugin adds tasks to your build to create, edit, run jmeter tests and generate HTML reports from run results. You can include performance tests in your continuous integration workflow.

The newest release version is 1.3.4, you should always use the newest version possible. There are some known problems with older versions, see the [known issues](https://github.com/kulya/jmeter-gradle-plugin/wiki/Usage-Guide#known-issues) section for details. You should also try and use the newest version of jmeter possible, they include bug fixes and performance improvements.

#Basic Configuration
## Adding the plugin to your project
To include this plugin in your build, 
* Add the plugin to your build.gradle
* Add mavenCentral to your repositories
* and finally add jmeter-gradle-plugin to your classpath

Here is a minimal example:

    apply plugin: 'jmeter'
    buildscript {
        repositories {
            mavenCentral()
        }
        dependencies {
            classpath "com.github.kulya:jmeter-gradle-plugin:1.3.4-2.13"
        }
    }

Note: versions earlier than 1.3.2 aren't available on maven central, and they use a different groupID. See also. 

Here is an example including all jmeter plugin dependencies:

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
        jmeterPluginJars = ["groovy-all","jmeter-plugins-standard","jmeter-plugins-common","jmeter-plugins-extras","jmeter-plugins-extras-libs", "jmeter-plugins-webdriver"]
    }

##Creating a test
You can create a jmx file using jmeter elsewhere and simply drop the jmx file into `$project.dir/src/test/jmeter`.
The plugin expects jmeter test files to be in this location by default. You can override the location by setting either the `srcDir` or the `jmeterTestFiles`  properties. See [Advanced Configuration](https://github.com/kulya/jmeter-gradle-plugin/wiki/Usage-Guide#advanced-configuration) for more details.

##Running your test


#Advanced Configuration
##modifying properties
Standard Jmeter properties can be passed to this plugin with these Gradle properties:

* srcDir - Directory with JMeter test files if you want include them all without strict order [ '$project.dir/src/test/jmeter' by default ]
* includes - JMeter files that you want to include at build
* excludes - JMeter files that you want to exclude from build
* jmeterTestFiles - List of JMeter test files (overrides srcDir)
* reportDir - Directory where you want to store your reports [ '$project.buildDir/jmeter-report' by default ]
* enableReports - Enable/Disable report generation [ true by default ]
* jmeterIgnoreFailure - Ignore JMeter failures [ false by default ]
* jmeterIgnoreError - Ignore JMeter errors [ false by default ]
* reportPostfix - Postfix that you want to use at report file [ "-report.html" by default ]
* reportXslt - Report XSLT location, if you want to use custom transformation
* jmeterPropertyFile - alternate properties file to be used with the -p jmeter option [ 'srcDir/jmeter.properties' by default ]
* jmeterUserProperties - List of JMeter user properties
* maxHeapSize - Max heap size for jmeter process by default set to 512M. Support any walue that -Xmx property support.
* jmeterPluginJars - specify plugin Jar files by module name; for example: ["groovy-all","jmeter-plugins.*"]. also requires adding matching dependency in the project dependencies.
* jmeterEditFile - JMeter file that you want to edit. This is used for jmeterEditor Task
* jmeterUserPropertiesFiles - List of user properties files

##jmeter plugins
##additional java libraries
##changing jvm parameters
##proxy configuration

#Using version 1.3.1 or older

#Known Issues
version 1.3.3 transitive dependency issues in 2.12 and 2.13
version 1.3.2 startup issues
version 1.3.1 missing add()