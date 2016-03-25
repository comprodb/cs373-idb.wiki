## Design

### Models and Attributes

![UML Diagram](http://yuml.me/46ae1784)
Our design is based around three main pillars of information: Users, Contests, and Problems. 

#### Users
Users are uniquely identified by their **handle**. The handle is a username chosen by competitive programmers on the Codeforces website. Searching for a User by their unique handle will give you the following information about that user:
* The **name** of the user.
* The **rating** is a numerical representation of the user's skills and abilities when it comes to competitive programming. It is similar to the standard Elo rankings used for chess.
* The **rank** is a textual representation of the user's rating. Ratings range from recruit to legendary grandmaster, and are achieved along with rating. 
* The **registration date** of the user.

#### Problems
Problems are uniquely identified by the tournament they were used in as well as that problem's index. For example, the second problem of contest 477 is identified as problem 477B. Each problem is given a description on the Codeforces website. Searching for 

Users are uniquely identified by their **handle**. The handle is a username chosen by competitive programmers on the Codeforces website. Searching for a User by their unique handle will give you the following information about that user:
* The **name** of the user.
* The **rating** is a numerical representation of the user's skills and abilities when it comes to competitive programming. It is similar to the standard Elo rankings used for chess.
* The **rank** is a textual representation of the user's rating. Ratings range from recruit to legendary grandmaster, and are achieved along with rating. 
* The **registration date** of the user.

### Documentation