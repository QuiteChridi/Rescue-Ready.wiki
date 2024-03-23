# Class Diagrams
## Diagram of entire Project
![ClassDiagram-Whole_Application.drawio](uploads/7292ae2e8ea5c06df08c2e6a88b2a5de/ClassDiagram-Whole_Application.drawio.png)
- This diagram shows all classes and interfaces used. The relationship between the Controllers and Models packages show, that Controllers is in no way dependent on Models.  
## Login Controller - Scoreboard Controller
![Login_ScoreboardController](uploads/1251a57bb151fca1cd8b0e8cd33dc363/Scoreboard_Controller.drawio.png)
- The Login Controller depends on the AccountManager interfaces to fulfill its responsibilities of creating new Accounts and verifying existing log-in credentials.
- The Scoreboard Controller depends on the AbstractHighscoreFactory to fulfill its responsibilities of rendering the Highscore Page according to the selected quiz and logged in user
## Friend Controller - Message Controller
![Message_Controller.drawio](uploads/692d8ecc5cf3d44d8c97c9fd0db470e8/Message_Controller.drawio.png)
- The Friend Controller depends on the Friend Manager interface to fulfill its responsibilities of managing Friendships
- The Message Controller depends on the Message interface to fulfill its responsibilitie of sending and receiving user messages from and to the Front end.
## Quiz Controller
![QuizController](uploads/e9040b7b4764cf39ba8c383342984620/QuizController.png)
- The Quiz Controllers most crucial dependency is the AbsctractQuizFactory and the Quiz Class which are used for rendering the Quiz and Quiz Selection Pages as well as keeping track of the progress of the quiz. The JokerGetter is needed to render the correct Jokers. 
It also needs the AbstractUserFactory and the AbstractHighscoreFactory to save the Results of the quiz to the database. 
## Inventory Controller
![ClassDiagram-InventoryController.drawio](uploads/19b22a33c6dc93401da1301a7265f238/ClassDiagram-InventoryController.drawio.png)
- The Inventory Controller is responsible for managing a Players Inventory i.e. owned Coins and Jokers, as well as rendering the Shop Page therefore it needs the AbstractJokerFactory as well as the AbstractUserFactory
## Profile Controller
![ClassDiagram-ProfileController.drawio](uploads/fe41508dd67a37f54b8c535b865ed6dc/ClassDiagram-ProfileController.drawio.png)
- The Profile Controller renders User Profiles and manages the Changes to User Data on the Profile page. Since the score is also shown on the Profile, it depends on the AbsctractHighscoreFactory 