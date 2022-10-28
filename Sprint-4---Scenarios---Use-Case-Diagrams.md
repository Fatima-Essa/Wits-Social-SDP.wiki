***

|Use Case Name   |Registration|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires to create an account on the platform|
|Preconditions   |-The user must have access to an internet connection <br />-The user must have access to the platform|
|Postconditions  |-The user's details will be stores in the database <br /> -The user will be able to login with these credentials and verify email with first login.| 

**Brief Description**

The user is prompted to create an account on the platform. They enter their details, it gets validated and the registration is successful

**Basic Flow:**

User enters details into registration fields
The system validates and verifies the details and stores details in a database
The system creates an account for the user
The user is able to login with these credentials

**Exceptions:**

The user enters invalid information

The user already has an account

The system is offline

**Use Case Diagram:** 
  
![Registration](https://user-images.githubusercontent.com/93796656/188797465-9b51d81a-e212-4f7b-8e8b-6a6f131dee4e.png)

          
***

|Use Case Name   |Login|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires to log into platform|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform|
|Postconditions  |-The user's will be redirected to the home landing page <br /> -The user will be able to use the platforms services|

**Brief Description**

The user is prompted to enter their login credentials on the platform. They enter their details, it gets validated. If it is their first time login in, a email validation is first done and then user is successfully logged in.

**Basic Flow**

User enters details into login fields
The system validates and verifies the credentials against that in a database
User validated email if logging in for the first time
The user is redirected to the home landing page

**Exceptions:**

The user enters invalid credentials
The system is offline

**Use Case Diagram:**

![Login](https://user-images.githubusercontent.com/93796656/188798252-fd55c3f8-69f5-4bca-b472-baf8403be607.png)


***

|Use Case Name   |Navigation Bar|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires use the platforms services|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in|
|Postconditions  |-The user's will have access to all pages in application <br /> -The user will be able to use the platforms services|

**Brief Description**

The user has access to the navigation bar where they can then subsequently choose which page they would like to proceed to.

**Basic Flow**

User presses the button in nav bar of which they choose to proceed to
The system validates the clicked button
The user is redirected to the page they have selected

**Exceptions:**

The user does not choose a button and thus stays on the default homepage.

The system is offline

**Use Case Diagram:**

![NavBar drawio](https://user-images.githubusercontent.com/93796656/188819993-105f795d-024e-474b-831e-af1b02697567.png)

***

|Use Case Name   |Account Profile Page|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires to view account page and all relevant information to the account|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in|
|Postconditions  |-The user's will have access to all account page functionality <br /> -The user will be able to use the account pages services and view all account specific information|

**Brief Description**

The user has access to the account page which has varying functionality such as viewing information such as the amount of following and followers, the users post and the ability to create/update the users profile pic.

**Basic Flow**

User goes to account profile page via nav bar.
User can view all account information.
The user can view default bio.
The user can view the amount of following and followers they have.
User can view their posts and then interact with them.
User can view who follows them and who they follow.
The user upload a profile pic, view an existing profile pic, or update to a new profile pic.

**Exceptions:**

The user does not choose to be on the account page

The system is offline

**Use Case Diagram:**

![AccountPage drawio](https://user-images.githubusercontent.com/93796656/195882610-b193252c-98e7-4cbe-b08e-634235ffc515.png)

***

|Use Case Name   |Add Post Pop-up Page|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires to create a post|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in|
|Postconditions  |-The user's will be able to create a post from this page <br /> -The user will be able cancel the request if they like|

**Brief Description**

The user has access to the post pop-up which has the single functionality of creating a post which contains an image and a caption.

**Basic Flow**

User navigates to pop-up via nav-bar
User can create a post

**Exceptions:**

The user does not choose to create a post

The system is offline

**Use Case Diagram:**

![PostPop-Up drawio](https://user-images.githubusercontent.com/93796656/192212113-6e5655ab-3f6a-4a0c-a6d4-3a513cd63cf0.png)

***

|Use Case Name   |Homepage|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires use the platforms services namely services available on the homepage|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in|
|Postconditions  |-The user's will have access to all homepage functionality <br /> -The user will be able to use the homepages services and view all specific/relevant information|

**Brief Description**

The user has access to the homepage which has varying functionality. The functionality starts at viewing all posts which a user can inter act with. It then allows the user to view other suggested users and their accounts. This enables the following/unfollowing functionality

**Basic Flow**

User goes to homepage via nav-bar
User can view all posts and interact with them
User can view suggested users
User can view other users profile pages 
User can follow/unfollow these account via profile page as well as view their profile specific information.
User can save posts at the click of a bookmark button.
Users can change the background of the page to their desired colour.

**Exceptions:**

The user does not choose to be on the homepage

The system is offline

**Use Case Diagram:**

![Homepage drawio](https://user-images.githubusercontent.com/93796656/198653317-f6313799-f965-40dd-8be4-2f6d193a420a.png)

***

|Use Case Name   |Explore Page|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires use the platforms services namely services available on the explore page|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in|
|Postconditions  |-The user's will have access to all explore page functionality <br /> -The user will be able to use the explore pages functionality and view all specific/relevant information|

**Brief Description**

The user has access to the explore page which has varying functionality. The functionality starts at viewing all posts which a user can interact with.

**Basic Flow**

User goes to explore page via nav-bar
User can view all posts on the entire platform and interact with them

**Exceptions:**

The user does not choose to be on the explore page

The system is offline

**Use Case Diagram:**

![ExplorePagedrawio](https://user-images.githubusercontent.com/93796656/195883366-2970320f-3ac5-4513-839b-ff3d4d689389.png)

***

|Use Case Name   |Saved Posts Page|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires use the platforms services namely services available on the explore page|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in|
|Postconditions  |-The user's will have access to all saved posts <br /> -The user will be able to use the saved posts pages functionality and view all specific/relevant information|

**Brief Description**

The user has access to the saved posts page which has varying functionality. The functionality starts at viewing all posts which a user has saved. Her the user can view/interact with their various saved posts

**Basic Flow**

User goes to saved posts via nav-bar
User can view all saved posts and interact with them

**Exceptions:**

The user does not choose to be on the saved posts page

The user does not have any saved posts

The system is offline

**Use Case Diagram:**

![SavedPosts drawio](https://user-images.githubusercontent.com/93796656/195883955-32e42dcc-552f-4516-843c-257b4dbab74a.png)

***

|Use Case Name   |Settings Page|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires use the platforms services namely services available on the settings page|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in|
|Postconditions  |-The user's will have access to all settings page functionality <br /> -The user will be able to use the settings page functionality and view all specific/relevant information|

**Brief Description**

The user has access to the settings page which has varying functionality. The 2 main purposes of the settings page is for the user to change their full name and their bio

**Basic Flow**

User goes to settings page under profile pic in nav-bar
User can change their bio and full name on the settings page 

**Exceptions:**

The user does not choose to be on the settings page

The system is offline

**Use Case Diagram:**

![SettingsPage drawio](https://user-images.githubusercontent.com/93796656/195884832-b9a2b0bc-6267-4c41-b89e-0d4a4042f870.png)

***

|Use Case Name   |Add Tweet Pop-up Page|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires to create a tweet|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in|
|Postconditions  |-The user's will be able to create a tweet from this page <br /> -The user will be able cancel the request if they like|

**Brief Description**

The user has access to the post tweet pop-up which has the single functionality of creating a tweet which contains an string of user selected characters.

**Basic Flow**

User navigates to pop-up via nav-bar
User can create a tweet

**Exceptions:**

The user does not choose to create a tweet

The system is offline

**Use Case Diagram:**

![TweetPostPop-Up drawio](https://user-images.githubusercontent.com/93796656/198648675-3d824f06-3170-43c3-899d-c00793f7f213.png)

***

|Use Case Name   |Tweet Homepage|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires use the platforms services namely services available on the tweet homepage|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in|
|Postconditions  |-The user's will have access to all tweet homepage functionality <br /> -The user will be able to use the tweet homepages services and view all specific/relevant information|

**Brief Description**

The user has access to the homepage which has varying functionality. The functionality starts at viewing all tweets which a user can inter act with. It then allows the user to view other suggested users and their accounts. This enables the following/unfollowing functionality

**Basic Flow**

User goes to tweet homepage via nav-bar
User can view all tweets and interact with them
User can view suggested users
User can view other users profile pages 
User can follow/unfollow these account via profile page as well as view their profile specific information.

**Exceptions:**

The user does not choose to be on the tweet homepage

The system is offline

**Use Case Diagram:**

![TweetHomepage drawio](https://user-images.githubusercontent.com/93796656/198654821-6056a44a-e26a-44df-ac9d-24fa382f3797.png)

***

|Use Case Name   |Wits Social Helper Bot|
|----------------|----------|
|Initiating Actor|User|
|Triggering Event|User desires use the platforms services namely services available on the Wits Social Helper Bot.|
|Preconditions   |-The user must have access to an internet connection <br /> -The user must have access to the platform <br /> - The user must be registered and logged in|
|Postconditions  |-The user's will have access to all helper bot<br /> -The user will be able to interact with the helper bot.|

**Brief Description**

The user has access to the helper bot which has one main functionality. It's functionality lies in its ability to respond to users queries, questions and remarks. The helper bot is there to allow user to navigate smoothly through the app and get assistance when stuck. The helper bot uses AI to generate responses custom made to the users inquiries and has all information relevant to the application.

**Basic Flow**

User goes to helper bot page via nav-bar
User can message and interact with helper bot
User will receive responses and solutions to issues from AI helper bot.

**Exceptions:**

The user does not choose to be on the helper bot page.

The system is offline

**Use Case Diagram:**

![WitsSocialHelperBot drawio](https://user-images.githubusercontent.com/93796656/198660207-845e1686-f195-443d-9de5-422dfd43ff1c.png)

***
