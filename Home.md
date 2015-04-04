Welcome to the mapreduce wiki!

# Report
Report should cover the following points
* Describe the implementation
* Interesting improvements 
* Interesting Measurements
* Tasks performed by each team member

##Related Projects:
* https://github.com/mit09/my-mapreduce-api
* https://github.com/mit09/my-mapreduce-client

### mvn dependency:
https://gist.github.com/mit09/a2ef0208a31718928b85

###Running mapper on slave node: 
go to target/classes folder &  java -cp .:/home/mit/Desktop/input/client/target/client-1.0-SNAPSHOT-jar-with-dependencies.jar neu.mapreduce.api.mapper.FooImpl

###Updating the local maven for API
mvn install:install-file -Dfile=/home/mit/Desktop/input/api/target/api-1.0-SNAPSHOT.jar   -DgroupId=API  -DartifactId=api  -Dversion=1.0-SNAPSHOT  Dpackaging=jar -DgeneratePom=true


####Running Mapper on slave
java -cp .:/home/mit/Desktop/input/my-mapreduce-client/target/client-1.0-SNAPSHOT-jar-with-dependencies.jar neu.mapreduce.api.mapper.FooImpl