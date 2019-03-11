The Gradle plugin is similar xgettext - it extracts translatable strings from source code and generates a .pot file (.po template).

## Set up

First, add the plugin to your build.gradle

```gradle
buildscript {
    repositories {
	mavenLocal()
        mavenCentral()
    }
    dependencies {
        classpath 'org.mini2Dx:gettext-gradle-plugin:1.0.1'
    }
}

...

project(":your-project") {
    apply plugin: "org.mini2Dx.gettext"
...
```

Next, configure your project to extract the strings. For example, let's say we have a UI package containing all of our UI code and we want to extract strings everywhere that the [GetText class](https://mini2dx.github.io/gettext/javadoc/1.0.0/org/mini2Dx/gettext/GetText.html) is invoked. The following configuration will generate a ui.pot in the _build/gettext_ folder.

```gradle
project(":your-project") {
    apply plugin: "org.mini2Dx.gettext"

    ...

    gettext {
        ui {
            srcDir = 'src'
            include = '**/ui/**/*.java'
            outputFilename = 'ui.pot'
        }
    }
}
```

## Supported File Types
The plugin supports extracting strings from several file types with various limitations.

### .java
The plugin can extract from .java files wherever the [GetText class](https://mini2dx.github.io/gettext/javadoc/1.0.0/org/mini2Dx/gettext/GetText.html) is used.

The plugin supports basic variable resolution for final and static strings. It will not detect strings that use variable concatination. If you're unsure, please refer to the [test resources](https://github.com/mini2Dx/gettext/tree/master/gettext-gradle-plugin/src/test/resources) for samples on what usages can be detected.

Translator notes can be extracted if the line before the GetText invocation contains the following format:
```java
//#. This is a translator comment
System.out.println(GetText.tr("Translate this string"));
```

### .lua

### .txt