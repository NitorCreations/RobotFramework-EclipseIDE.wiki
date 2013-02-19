### Installing the Eclipse Plugin


1. Start Eclipse, then select Help > Install New Software.
2. Click Add, in the top-right corner.
In the Add Repository dialog that appears, enter "RobotFramework-EclipseIDE" for the Name and the following URL for the Location:
    http://sourceforge.net/projects/robotide/files/
3. Click OK.
4. In the Available Software dialog, select the checkbox next to Robot Framework Eclipse IDE and click Next.
5. In the next window, you'll see a list of the tools to be downloaded. Click Next.
6. Read and accept the license agreements, then click Finish.
7. When the installation completes, restart Eclipse.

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