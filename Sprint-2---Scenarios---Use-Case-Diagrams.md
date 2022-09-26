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
The user upload a profile pic, view an existing profile pic, or update to a new profile pic.

**Exceptions:**

The user does not choose to be on the account page

The system is offline

**Use Case Diagram:**

![AccountPage drawio](https://user-images.githubusercontent.com/93796656/192211027-f1f58a9f-8d0e-4681-bef8-77a91fd8d651.png)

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

**Exceptions:**

The user does not choose to be on the homepage

The system is offline

**Use Case Diagram:**

![Homepage drawio](https://user-images.githubusercontent.com/93796656/192213547-09930ed4-8f4a-47df-bfce-6c5ac30e1128.png)

***

