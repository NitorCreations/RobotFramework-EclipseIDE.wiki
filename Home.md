Welcome to the RobotFramework-EclipseIDE wiki!

# What is RobotFramework-EclipseIDE

An Eclipse IDE plugin for the [Robot Framework test automation tool](https://code.google.com/p/robotframework/)

# Features

* Support for .txt files only
* Syntax coloring
* Hyperlinks to keyword definitions
* Hyperlinks to global variable definitions
* Hyperlinks to resource files
* Hyperlinks to variable files
* Code completion for keyword calls
* Code completion for global variables
* Error checking (experimental)

# Todo

    User cannot save with invalid birthday
      [Template]  SomeKeyword
      SomeArgumentWhichIsNotAKeyword

* SomeKeyword should be a link
* SomeArgumentWhichIsNotAKeyword should not be a link

***

    Resource  ../foo_resources.txt
    Resource  ../bar_resources.txt

* lines highlighted differently

***

    ${value}=  Get From Dictionary  ${dict}  key

* "Get From Dictionary" should be linked

***

    Suite Setup  Somebody set us up the bomb
    Test Setup  Defuse bomb
    Test Teardown  All your base are belong
    Suite Teardown  Lorem ipsum

* keywords should link

***

    Variables  somevars.py

* should link
* should evaluate

***

[Robot Framework User Guide](https://robotframework.googlecode.com/hg/doc/userguide/RobotFrameworkUserGuide.html?r=2.6.2#behavior-driven-style)
