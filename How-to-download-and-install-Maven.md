### Windows
Download Maven (binary zip archive format) from the following [link](https://maven.apache.org/).

Once you have downloaded it, create a folder named "maven" in "C:\" this is a safe place of your computer and ensures you will not remove the files containing maven accidentally, after you will have to extract the downloaded zip into the "maven" folder created. 

The next process will be to add Maven your Path variable, in order to do this go to Control Panel > System and Security > System > Advanced system configuration. Click on Environment Variables, and edit select Path on User variables and click edit, once you are in the next screen click new and copy the root to the bin folder inside apache-maven-x.x.x (been x.x.x the version installed) for example this was the root in my case "C:\maven\apache-maven-3.5.2\bin", finally save before exiting.

### Linux
Installing Maven in Linux is easy and straightforward, you will just have to type the following command:

```
sudo apt-get install maven
```

## How to run the application
### Prepare files for running process
In order to run the application in batch format we should first generate the .jar file needed in the running process. This will all be done by typing the following command while been located in the folder where we have the pom.xml file.

```
cd (location of pom.xml)
mvn package
```
The next process is to move the generated .jar file one level up from the target folder with the following command.

#### In Windows
```
cd target
move .jar ../
cd ..
```

#### In Linux
```
cd target
mv .jar ../
cd ..
```