Bndtools
--------

* Open the build.bnd file in the cnf project and add an **Indexed Repository**

![](http://bryanhunt.github.io/eMongo/web/install/bndtools_1.png)

* name: **eMongo** 
* locations: http://bryanhunt.github.com/eMongo/releases/1.0.0/index.xml.gz (use the URL for the appropriate relsease version).
* Click **Finish**

![](http://bryanhunt.github.io/eMongo/web/install/bndtools_2.png)

If you will be using the JUnit utilities in eMongo, you will also need to add the [eUnit](https://github.com/BryanHunt/eUnit/wiki) repository.  Please see the eUnit [Install Guide](https://github.com/BryanHunt/eUnit/wiki/Install-guide) for further instructions.

It may be easier to use the Source tab to make the changes since you will probably want to include ${ext.repositories.-plugin} and my 3rd party libraries.  For example:

![](http://bryanhunt.github.io/eMongo/web/install/bndtools_3.png)

p2/PDE
------

###Create a target definition

* Select File -> New -> Target Definition

![](http://bryanhunt.github.io/eMongo/web/install/target_definition_1.png)

* Click **Next**
* Select the project to contain the target file, give the file a name.target, and click **Finish**

![](http://bryanhunt.github.io/eMongo/web/install/target_definition_2.png)

###Add the dependencies

The eMongo JUnit utilities depends on eUnit, JUnit, and Hamcrest.  You may use any p2 repository for the JUnit and Hamcrest dependencies, or you may use my 3rd party library repository.

* In the target editor, click **Add...**
* Select **Software Site** and click **Next**
* Work with: http://bryanhunt.github.com/3rd-party-libs and press **Return**
* Check **Hamcrest** and **JUnit** then click **Finish**

![](http://bryanhunt.github.io/eMongo/web/install/target_definition_3.png)

###Add the eUnit repository (optional)

* In the target editor, click **Add...**
* Select **Software Site** then click **Next**
* Work with: http://bryanhunt.github.com/eUnit/releases/1.0.0/ (use the URL for the appropriate relsease version) and press **Return**
Check **eUnit** then click **Finish**

![](http://bryanhunt.github.io/eMongo/web/install/target_definition_4.png)

###Add the eMongo repository

* In the target editor, click **Add...**
* Select **Software Site** then click **Next**
* Work with: http://bryanhunt.github.com/eMongo/releases/1.0.0/ (use the URL for the appropriate relsease version) and press **Return**
Check **eMongo** then click **Finish**

![](http://bryanhunt.github.io/eMongo/web/install/target_definition_5.png)

###Set the target platform

* Save the target definition file
* Click **Set as Target Platform** in the editor

![](http://bryanhunt.github.io/eMongo/web/install/target_definition_6.png)