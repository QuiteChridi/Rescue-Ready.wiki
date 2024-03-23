# Class Diagrams
## Diagram of entire Project
![ClassDiagram-Whole_Application.drawio](uploads/7292ae2e8ea5c06df08c2e6a88b2a5de/ClassDiagram-Whole_Application.drawio.png)
- This diagram shows all classes and interfaces used. The relationship between the Controllers and Models packages show, that Controllers is in no way dependent on Models.  
## Login Controller - Scoreboard Controller
![Scoreboard_Controller.drawio](uploads/7bb5424ec182a048adbcc3fb6b6d69cb/Scoreboard_Controller.drawio.png)
- The Login Controller depends on the AccountManager interfaces to fulfill its responsibilities of creating new Accounts and verifying existing log-in credentials.
- The Scoreboard Controller depends on the AbstractHighscoreFactory to fulfill its responsibilities of rendering the Highscore Page according to the selected quiz and logged in user
## Friend Controller - Message Controller
![Message_Controller.drawio](uploads/a959c204d144d358374d6cf15d9df770/Message_Controller.drawio.png)
- The Friend Controller depends on the Friend Manager interface to fulfill its responsibilities of managing Friendships
- The Message Controller depends on the Message interface to fulfill its responsibilitie of sending and receiving user messages from and to the Front end.
## Quiz Controller
![ClassDiagram-QuizController.drawio](uploads/5c142bf00794addb7c87c955dbabc209/ClassDiagram-QuizController.drawio.png)
- The Quiz Controllers most crucial dependency is the AbsctractQuizFactory and the Quiz Class which are used for rendering the Quiz and Quiz Selection Pages as well as keeping track of the progress of the quiz. The JokerGetter is needed to render the correct Jokers. 
It also needs the AbstractUserFactory and the AbstractHighscoreFactory to save the Results of the quiz to the database. 
## Inventory Controller
![ClassDiagram-InventoryController.drawio](uploads/61f2ba293ce4ea703cd67038be07f036/ClassDiagram-InventoryController.drawio.png)
- The Inventory Controller is responsible for managing a Players Inventory i.e. owned Coins and Jokers, as well as rendering the Shop Page therefore it needs the AbstractJokerFactory as well as the AbstractUserFactory
## Profile Controller
![ClassDiagram-ProfileController.drawio](uploads/f4b1583fb16f4b512af57779c6d827a8/ClassDiagram-ProfileController.drawio.png)
- The Profile Controller renders User Profiles and manages the Changes to User Data on the Profile page. Since the score is also shown on the Profile, it depends on the AbsctractHighscoreFactory 