# Overview
This is a part of a larger project found [here](https://github.com/cole-titze/releases/wiki/NHL-Game-Predicting-Project).
The premise of this program is to run nightly. It takes data collected by the [Nhl Data Cleaner](https://github.com/cole-titze/nhl-data-cleaner) and runs games that have not been played through the prediction model. The odds of the game's outcome are then stored back in the database for future use. 

Separately, inside the repo is a test method that will test given machine learning models and output the results of how the model did on the previous season's data. This test method will then save the best model as a pickle that is used by the nightly job. Ideally this testing process would be more decoupled from the nightly job.

# Architecture Diagram
<img width="708" alt="Screenshot 2023-03-28 at 9 06 38 PM" src="https://user-images.githubusercontent.com/95884122/228407786-e104185b-2ee4-4560-b5c6-93a8ad06dfee.png">

This is the overall execution architecture of the program. GamePredictionTrigger grabs all environment secrets and starts the program. Math models first grabs the cleaned games from the database. Then the saved model is loaded and all games that have not been played are ran through the model. The outputted predictions are then stored to the database.