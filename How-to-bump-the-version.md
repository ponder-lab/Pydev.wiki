# How to Bump the Version

Using the instructions in https://github.com/ponder-lab/Pydev/blob/pydev_9_3/pom.xml#L98-L101 , you shuld use the following command to upgrade the version:

``mvn -o tycho-versions:set-version -Dtycho.localArtifacts=ignore -DnewVersion=<version>-SNAPSHOT``

`<version>` should be the version you want to change it to. 

Afterward, manually change the version to `<version>` on `com.python.pydev.runalltests` to the `pom.xml` and `MANIFEST.MF` as they're not updated there. If this is not doen, the proejct will not build in `mvn` because it wouldn't have the correct version. The `mvn -o tycho-versions:set-version -Dtycho.localArtifacts=ignore -DnewVersion=<version>-SNAPSHOT` doesn’t change the version on those files, so you have to do it manually.