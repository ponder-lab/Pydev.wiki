# How to Bump the Version

Using the instructions in https://github.com/ponder-lab/Pydev/blob/1404f86a651c07840cd0f4ef93bb1c1de65c9540/pom.xml#L98-L101 , you should use the following command to upgrade the version:

``mvn -o tycho-versions:set-version -Dtycho.localArtifacts=ignore -DnewVersion=<version>-SNAPSHOT``

`<version>` should be the version you want to change it to. 

Afterward running that instruction, you should manually change the version to `<version>` on `com.python.pydev.runalltests` (one of Pydev plugins) in the files `pom.xml` and `MANIFEST.MF`. Running the command above does not change it automatically, this is why you have to do it manually. If this is not done, the project will not build in `mvn` because it wouldn't have the correct version.