Various parts of the Application have been tested. We chose to test parts that are critical as well as parts that were identified as easy points of failure. 

## Unit Tests
As for the Unit tests we chose to add tests for the UserFactory as well as the Highscore Factory since all factories are pretty similar, with the UserFactory being the most complicated one. The tests use an inMemory database and therefore require no connection to the university network. The Implementation of Highscore is also tested.
- The tests are located at tests/models/

We also added Unit tests for the LoginController and the ProfileController.
- The tests are located at tests/controllers/

## Component Tests
Our component Tests aim to test the two most important features, being the Log in funcitonality and the serious game mechanic

The key difference between those thests and the Unit tests is, that they use a real Application environment, therefore those tests cannot be run without a connection to the university network.

- The log in tests are located at tests/integrationTests/LogInTest.
- The quiz tests are located at tests/integrationTests/QuizTest.

## Integration Tests
Due to a bug in Intellij we were not able to test the Front-End of the Application
