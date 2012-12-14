### Eclipse update site

http://sourceforge.net/projects/robotide/files/

### Installing manually

Download the [Robot IDE 1.0.6 jar file](https://github.com/downloads/NitorCreations/RobotFramework-EclipseIDE/com.nitorcreations.robotframework.eclipseide_1.0.6.jar) (direct link). You can also download the <code>jar</code> -file from our [downloads](https://github.com/NitorCreations/RobotFramework-EclipseIDE/downloads) page. 

Close your Eclipse and copy the <code>jar</code> -file to your Eclipse's plugin directory. You can find the plugin directory under your Eclipse installation directory, eg. <code>~/eclipse/plugins</code>.

Restart your Eclipse and you can now open files with Robot IDE. See [usage](Usage) for more information about using the plugin.

### Uninstalling manually installed plugin

Close your Eclipse and go to your Eclipse plugin directory, usually something like <code>~/eclipse/plugins</code> and delete or move the Robot IDE plugin file. The plugin name is in the following format

    com.nitorcreations.robotframework.eclipseide_<version>.SNAPSHOT.jar

or

    com.nitorcreations.robotframework.eclipseide_<version>.jar

depending whether you have installed a stable version or a development version of the plugin. Restart your Eclipse and Robot IDE has been uninstalled.
