# App Description
Habitica is an open source habit building program, which encourages people to live their life as an rpg game. By winning or losing experience with every daily activity (habit) they perfom, the users can customized their avatar as they level up with each successfull activiy.

# Architecture
The app has an ApiService which gets, updates and posts all the information related to the user's account and the user's avatar. To do this the project uses Flowable Rx, that implements the Reactive-streams pattern for each service. Furthermore the app has a verifier to check if the user has purchased the app or if he is a free user.

The app main class is developed on kotlin, and it's target SDK version is 28, which corresponds to Android Pie.

In addition, the app currently hava 5 test files that work on the api:
* BaseAPITests
* SocialAPITests
* TagAPITests
* TaskAPITests
* UserAPITests
These tests are made with Rx (ReactiveX) observers.

# Exploratory tests
For this task I downloaded the app in order to explore the different features the app offers.

##Log in / Sign up 
First of all the user will need to log in, if he/she doesn't have an account, a sign up will be needed. For this feature the player will have the possibility to sign up with his facebook or google account, or by filling up a form asking for the following information:
* Username
* Email
* Password
If the user has an account he/she will nedd to provide his/her username and password.

## Avatar customization
When the registration is done the player will proceed with one of the most important features, the creation of the avatar. Here he/she will have the possibility to choose between a variety of characteristic for the avatar, like:
* Type of body
* Hair
* Skin color
* Glasses
* Pony tail
And more...

## The game
Once the avatar is created, the main feature of the app will pop up, the the habit rpg. Here the player will see his stats (health and experience) and will find 4 tabs at the bottom of the screen:
* Habits
* Dailies
* To-dos
* Rewards

### Habits
In this section the user can find his list of habits, he can add a habit by telling if it's a possitive or negative habit, and by indicating how difficut it is.

### Dailies
This section is made to control all the activities the user has to do frequently, as the habits we can set the level of difficulty. In addition, the user can select the frequency of the task, the days of the week when he will perform it, and finally decide if he wants to get notifications and when he wants to get them

### To-dos
To-dos are those activities the user will perform only once. To add one of this activities to the list, the player has to provide the difficulty of the dask,furthermore he can add a checklist of task and a due date (if there's one). Plus, he can activate the notifications if he wants to.

### Rewards
By successfully completing the habits, dailies or to-dos, the player will get rearded with gold, which he can use topurchase items for his avatar in this section. This items will be equiped by the avatar, making it stronger and better. Moreover, with every succes the user will gain experience.