https://www.youtube.com/watch?v=ff5ZsthcSZw

* brew cask install java
* brew install maven
* brew install gradle
* brew cask install intellij-idea

(cask is for installing with UI components, java requires cask because of its UI components to the installer)

echo export "JAVA_HOME=\$(/usr/libexec/java_home)" >> ~/.bash_profile

* /Library/Internet Plug-Ins/JavaAppletPlugin.plugin
* /Library/Java/JavaVirtualMachines/jdk1.8.0_131.jdk/Contents
* /Library/PreferencePanes/JavaControlPanel.prefPane
* /Library/Java/Home

☺  echo $(/usr/libexec/java_home)                                                                     
/Library/Java/JavaVirtualMachines/jdk1.8.0_131.jdk/Contents/Home

In Intellij configure the JDK to the location above