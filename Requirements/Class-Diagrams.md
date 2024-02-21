# Class Diagrams
## Diagram of entire Project
![ClassDiagramFullView](uploads/702dce395a0303c52a445ef3e2487467/ClassDiagramFullView.png)
- This diagram shows all classes and interfaces used. The relationship between the Controllers and Models packages show, that Controllers is in no way dependent on Models.  
## Friend Controller - Login Controller - Scoreboard Controller
![Friend_Login_ScoreboardController](uploads/c89f1091849cfa4be99373d01fa5f1e9/Friend_Login_ScoreboardController.png)
- The Login Controller depends on the AccountManager interfaces to fulfill its responsibilities of creating new Accounts and verifying existing log-in credentials.
- The Friend Controller depends on the Friend Manager interface to fulfill its responsibilities of managing Friendships
- The Scoreboard Controller depends on the AbstractHighscoreFactory to fulfill its responsibilities of rendering the Highscore Page according to the selected quiz and logged in user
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