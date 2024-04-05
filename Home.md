# How to start the Application

## Web Interface

# How to start the Application

**Prerequisites**
- IntelliJ IDEA (recommended)
- SDK - Amazon Coretto version 11.0.21 (recommended)

**How to start**

1. clone the repository
2. open the Project using IntelliJ IDEA
3. select "Import project from external model" then select "sbt"
4. select an SDK (Amazon Coretto version 11.0.21 recommended) and create the project
5. open the SBT shell and type "run"
6. the application is started at [http://localhost:9000/](http://localhost:9000/)
7. You may now use the credentials "MaxMaxMustermann", "RescueReady" to log in or create a new Account, as you prefer. 
8. please note, that the project uses a volatile in Memory Database for Demo purposes, therefore all changes made are not retained upon restarting the application.

Note: Play may ask you to apply Database evolutions. If so click the "Apply Evolutions" button. This is used to ensure the correct state of the database.



## Authors Interface

**Prerequisites**

- Connection to the Network of the University of Würzburg (mandatory)
- IntelliJ IDEA (recommended)

**How to start**

1. clone the repository
2. open the Project using IntelliJ IDEA
3. select "Import project from external model" then select "sbt"
4. open the SBT shell and type "run"
5. the required information to login is already typed in, just click "login"
6. please note, that you need to be connected to the Network of the University of Würzburg, either directly or via VPN. The application will not be able to connect to the Database and therefore **will not run after login** otherwise.


# Requirements

<table>
<tr>
<th>Nummer</th>
<th>Beschreibung</th>
<th>Bearbeitet</th>
<th>Verantwortliche/r</th>
<th>Bewertung</th>
<th>Links</th>
</tr>
<tr>
<td>M1</td>
<td>All applications have to be runnable without modifications by the supervisors.</td>
<td>

* [x]  
</td>
<td>Whole team</td>
<td>

</td>
<td>See application</td>
</tr>
<tr>
<td>M2</td>
<td>The final Group Member Evaluation online form has to be filled out by every team member before the hand over submission deadline.</td>
<td>

* [x]  
</td>
<td>Whole team</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>M3</td>
<td>A web interface allows users to create accounts and to log in.</td>
<td>

* [x]  
</td>
<td>Jannis</td>
<td>

</td>
<td>See application</td>
</tr>
<tr>
<td>M4</td>
<td>Logged in users can play a serious game.</td>
<td>

* [x]  
</td>
<td>Christoph, Moritz, Nicolas</td>
<td>

</td>
<td>See application</td>
</tr>
<tr>
<td>M5</td>
<td>All user data, all data necessary for the game mechanics, and the meaningful rewards are saved in and retrieved from a database.</td>
<td>

* [x]  
</td>
<td>Christoph, Jannis, Nicolas </td>
<td>

</td>
<td>See application</td>
</tr>
<tr>
<td>M6</td>
<td>A JavaFX interface allows authors to manage, i.e., create, read, update, and delete user data and all game objects managed in the database.</td>
<td>

* [x]  
</td>
<td>Anton, Moritz</td>
<td>

</td>
<td>See "01-group/authoring-tool" repository</td>
</tr>
<tr>
<td>M7</td>
<td>A short (1-2 min) video showcases both the serious game’s as well as the authoring tool’s features.</td>
<td>

* [x]  
</td>
<td>Whole team</td>
<td>

</td>
<td>

[Video](Requirements/Video)
</td>
</tr>

<tr>
<td>O1</td>
<td>Documentation of the architecture and interface design process, i.e., analog or digital interface mockups and class diagrams of both applications as well as an entity relationship diagram describing the database.</td>
<td>

* [ ]  
</td>
<td></td>
<td>
</td>
<td>
<tr>
<td>O2</td>
<td>Documentation of the architecture and interface design process, i.e., analog or digital interface mockups and class diagrams of both applications as well as an entity relationship diagram describing the database.</td>
<td>

* [x]  
</td>
<td>Christoph, Nicolas</td>
<td>

</td>
<td>
[Class Diagrams](Requirements/Class-Diagrams),
[Entity-Relationship Diagram](Requirements/ER-Diagram),
 [Figma Design Progress](Requirements/Figma%20Design%20Progress)
</td>
</tr>
<tr>
<td>O3</td>
<td>Application documentation, i.e., a user manual and JavaDoc code documentation.</td>
<td>

* [x]  
</td>
<td>Jannis</td>
<td>

</td>
<td>

[Manual](https://gitlab2.informatik.uni-wuerzburg.de/hci/teaching/sopra/student-material/ws23/01-group/play-server/-/wikis/Requirements/Manual)
</td>
</tr>
<tr>
<td>O4</td>
<td>High code quality, i.e., high reusability, modifiability, and modularity.</td>
<td>

* [x]  
</td>
<td>Christoph</td>
<td>

</td>
<td>

[Documentation of Code Quality](Requirements/Why%20our%20code%20is%20super%20clean)
</td>
</tr>
<tr>
<td>O5</td>
<td>Documentation of the software test process, e.g., unit tests, component tests, and integration tests.</td>
<td>

* [x]  
</td>
<td>Christoph</td>
<td>

</td>
<td>

[Test Documentation](Requirements/Tests)
</td>
</tr>
<tr>
<td>O6</td>
<td>The web interface shall be highly usable.</td>
<td>

* [x]  
</td>
<td>Moritz</td>
<td>

</td>
<td>

[Nielsen Heuristiken Rescue Ready](uploads/2ea524814a9ac6989de016b2b1fc8fb4/Nielsen_Heuristiken_Rescue_Ready.pdf)
</td>
</tr>
<tr>
<td>O7</td>
<td>The authors’ interface shall be highly usable.</td>
<td>

* [x]  
</td>
<td>Moritz</td>
<td>

</td>
<td>

[Nielsen Heuristiken Authoringtool](uploads/e4b580f9ea2be5d4562ae3a78fe23bb5/Nielsen_Heuristiken_Authoringtool.pdf)
</td>
</tr>
<tr>
<td>O8</td>
<td>Users can become friends and friends can view theirs friends’ profile page.</td>
<td>

* [x]  
</td>
<td>Jannis, Nicolas, Moritz</td>
<td>

</td>
<td>

[Friends](https://gitlab2.informatik.uni-wuerzburg.de/hci/teaching/sopra/student-material/ws23/01-group/play-server/-/wikis/Requirements/Friends)
</td>
</tr>
<tr>
<td>O9</td>
<td>Friends can send each other messages.</td>
<td>

* [x]  
</td>
<td>Jannis</td>
<td>

</td>
<td>

[Chat](https://gitlab2.informatik.uni-wuerzburg.de/hci/teaching/sopra/student-material/ws23/01-group/play-server/-/wikis/Requirements/Chat)
</td>
</tr>
<tr>
<td>O10</td>
<td>Game mechanics extension 1</td>
<td>

* [x]  
</td>
<td>Nicolas</td>
<td>

</td>
<td>

[Timer](Requirements/Game%20Mechanic%20Extension%201)
</td>
</tr>
<tr>
<td>O11</td>
<td>Game mechanics extension 2</td>
<td>

* [x]  
</td>
<td>Nicolas, Christoph</td>
<td>

</td>
<td>

[Joker](Requirements/Game%20Mechanic%20Extension%202)
</td>
</tr>

<td>O12</td>
<td> Game mechanics extension 3</td>
<td>

* [ ]  
</td>
<td></td>
<td>

</td>
<td>

</td>
</tr>

<tr>
<td>O13</td>
<td>Author interface extension 1</td>
<td>

* [x]  
</td>
<td>Moritz</td>
<td>

</td>
<td>

[Stats tab](Stats Tab)
</td>
</tr>

</table>

