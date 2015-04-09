* @amitash and @srikar: Created a socket for client and server communication for sending and receiving files. Also, wrote a splitFile class with tests for splitting the input file into 64MB blocks without loosing any records.
* @mit and @srikar: created a API project to include the interface for map, created a client Maven project to implement the map interface, bundled the client jar along with API jar as dependency, 
* @mit and @srikar: On the slave node, a function receives as input this jar + the class name that implemented the map interface, runs the map function, using generics ensured that this class implements map interface
* @mit and @srikar: experimented to run shell commands inside java program
* @mit : purged the my-mapreduce git repositatory to igonre target folder and files created by IDE
* @mit and @srikar: created the interface and implementation for MyContext
* @mit: created repositories on github for API and client and commit the existing codebase
* @mit, @srikar, @vishal: implemented shuffle phase, MyContext, MyWriteComparable, IntWritable, StringWritable, FloatWritable, WriteComparableFactory
* @amitash: implemented MasterShuffleMerge 
* @mit : extend MasterShuffleMerge to handle all values which implements MyWriteComparable
* @mit : created reducer interface, implement reducer and created a sample client reducer program
* @mit : updated mapper api to accept generic types