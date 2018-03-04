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

### Running the application
In order to run the application move the .xls and .csv files that are going to be used to the location where the .jar file is. TO run the application you will have to specify in this concrete order .xls mongoHOST .csv. 
The user can choose to either run a "localhost" instance of mongoDB or either use mongodb://admin:EIIASW2018$@ds229448.mlab.com:29448/db_loader_i2a" as their host
```
java -jar .jar .xls mongoHost .csv
```