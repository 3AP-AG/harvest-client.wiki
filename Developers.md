## Git model
We use the [git flow](http://nvie.com/posts/a-successful-git-branching-model/) model of development. Most git GUI tool have integrated support for this (e.g. SmartGit, SourceTree)

## Code style

This project follows https://google.github.io/styleguide/javaguide.html with the following exceptions:

3.3.1 -> Wildcard imports *are* allowed

Imports from here 
https://github.com/spring-projects/spring-framework/wiki/Code-Style

## Annotation Processing

Follow the setup at http://immutables.github.io/apt.html but use the paths `/generated` and `/generated_tests`.

In Intellij you will need to mark the generated sources manually: right click on each of the folders, `Mark directory as -> Generated Sources Root`
## Intellij Settings

#### list of feedback about all compiler errors

> You can configure IDEA (Setting | Compiler | Java compiler) to use eclipse compiler (ecj batch compiler) with the option "Proceed on errors". Combined with "automatic make" feature it will report all compilation errors found in the project.


#### import eclise formatter settings

This is just to generate code that already looks very similar to the end result

> IntelliJ IDEA is capable of importing code formatter settings from Eclipse without the use of any plugins. All you need to do is export settings from Eclipse: go to Eclipse’s Preferences → Java → Code Style→ Formatter and export the settings to an XML file via the Export All button. Then open IntelliJ IDEA Settings → Code Style → Java, click Manage, and import that XML file by simply clicking Import. Here is some more info on formatter capabilities: 

#### use eclipse formatter algorithm
This really makes the code uniform

Follow these instructions 
https://github.com/krasa/EclipseCodeFormatter#instructions

Then setup using eclipseFormatter.xml and eclipse.importorder

## Eclipse Settings

* Install Gradle Buildship plugin
* File -> Import... -> Existing Gradle Project -> use existing Gradle wrapper
* import EclipseFormatter.xml under Formatter for the current project
* import eclipse.importorder under Import order? 

## Infrastructure

gradle tests run on circleci @ https://circleci.com/gh/3AP-AG/harvest-client

any build on master is published to https://bintray.com/mnembrini/3ap/harvest-client