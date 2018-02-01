# CS5542 - Assignment # 1 - Due Date : 01/31/2018 at 11:59PM

## Spark Program, GitHub Account, ZenHub Tool Account
## @Authors: Tariq, Zeenat && Shah, Sayed Khushal

### Objectives<br>
The main objectives for Lab Assignment 1 are:
1. Make a Spark program to read data from data file provided and list the user ids based on their ratings > 25. 
2. Create a GitHub repository. Make source and documentation folder locally and sync it to remote GitHub. 
3. Create a board milestones and issues using Zenhub plugin for GitHub. <br>
### Features<br>
Apache Spark, Java, Scala, GitHub, ZenHub. <br>
### Steps <br>
1. The main task was to read file name u.data which is a data file using spark program. The file was split using tab delimiter and data was sorted, group by user id attribute and filtered by user rating which was greater than 25. The below image shows the code for creating session, program logic and program output in Spark for the task given. <br><br>
Create Session: <br>
![Create Session](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%201/Documentation/create_session.jpg)<br><br>
Spark Code: <br>
![Spark Logic](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%201/Documentation/code_userid.jpg)<br><br>
Result: <br>
![Output](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%201/Documentation/output.jpg)<br><br>

2. GitHub is a platform to bring distributed work together where members of team can work on the same project together from different location. Using GitHub we create repositories as private or public for uploading projects and can have access control over it. The below image shows the Github repository with the name “CS5542_KLZ_labassignments” <br /><br>

![Repository](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%201/Documentation/repository.jpg)<br><br>
![Synchronization](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%201/Documentation/wiki_sync.jpg)<br><br>
3. ZenHub is an agile software plug in integrated with GitHub to provide the statistical progress of work of team members of specific project. The below image shows the board, milestones, issues and analytics graph created in ZenHub plugin with GitHub. <br /><br>
Board: <br>
![Board](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%201/Documentation/board.jpg)<br><br>
Milestones: <br>
![Milestones](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%201/Documentation/5542-milestones.jpg)<br><br>
Issues: <br>
![Issues](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%201/Documentation/5542-issues.jpg)<br><br>
Analytics Graph: <br>
![Analytics Graph](https://github.com/zeenatkhushal/CS5542_KLZ_Assignments/blob/master/Lab%201/Documentation/5542-Analytics%20Graph%20BurnDown.jpg)<br><br>
### Configuration <br>
1. Scala 2.11.8 and Java Development Kit(JDK)1.8.0 were configured for Spark. <br>
2. An account was created in Github and a repository was created for Big Data Analytics and Applications assignments and it was made public. <br>
3. Zenhub is a chrome plugin synchronized with Github to provide Agile Software development process model. <br>
4. A wiki page was created for Assignments using Github. <br>
### Limitations <br>
For the given code, Sparkcontext and SparkConf should be imported. <br>
### References
https://github.com/zeenatkhushal/CS5551_KLZ_labassignments/wiki/LAB-1 <br>
https://spark.apache.org/docs/latest/building-spark.html
 
