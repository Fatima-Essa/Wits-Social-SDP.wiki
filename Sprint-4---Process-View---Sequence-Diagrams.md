### The Registration and Login Process

In order to use the application a user must be logged in. The user has the choice go logging in on the first page or clicking the registration button which will take them to a registration page.

On the login page the user may enter their details, if these are valid and the user has validated their email, the user will be redirected to the home page. If the user has not validated their email this will first occur and then the user will be taken to the homepage. Alternatively the user may click the "forgot password button" which will bring them to the forgot password pop-up. Here they will be prompted to enter their email address. If a user with that email address exist then they will be sent an email with a link allowing them to reset their password(the link sent also contains an authentication token). After entering a new password the user will be redirected to the login page and will also receive an email notifying them of the change.

On the registration page the user can enter their details and click the register button. If anything goes wrong with the registration, for example if the users username has already been taken, then the user will be notified of this. If the registration is successful the user will be redirected to the login page where they will have to login and validate their email.

![SequenceDiagram](https://user-images.githubusercontent.com/93796656/188800767-c709c55b-2a19-4bc8-aae6-3c6e4fc61c76.svg)

**Once logged in various processes can take place. These processes have been split up into smaller sequence diagrams for better understanding.**

### Navigation Bar

This navigation bar remains as a constant through out the application. It initially started with very few options with less than optimal functionality but will grow and expand through the sprints. Buttons on the navigation bar can be clicked and pressed on multiple times through the entire process of using the application.

![NavBar](https://user-images.githubusercontent.com/93796656/201822474-8422b67b-e7de-4e43-bf56-7ad26359f737.png)

### Post Pop-up

This pop-up is rendered to allow users to create posts with captions. This method can be invoked multiple times.

![PostPop-Up](https://user-images.githubusercontent.com/93796656/192206167-43e9b248-efa6-44b5-be59-b5e439c96d07.png)

### Homepage

On the homepage users are able to interact will all posts as much as they'd like. Users are able to click on posts to view them individually and in a larger formal. Users can also view other users profiles(by clicking on a suggested user or a username displayed on a post of comment) to follow them and view the rest of their account relevant information.

![HomePage-5](https://user-images.githubusercontent.com/93796656/201836516-86d4ca07-0e6b-4366-8b89-13f13583e7b8.png)

### Profile Page

Here users can view the amount of followers they have obtained and the amount they follow. Users can upload profile pictures and view their posts as well as interact with their posts.

![ProfilePage-2](https://user-images.githubusercontent.com/93796656/201837393-5d9d245b-e74b-4d05-9711-437f527d2a76.png)

### Settings Page

This page is rendered to allow users to change their bio and their full name.

![SettingsPage](https://user-images.githubusercontent.com/93796656/195864995-4dd6baf5-787b-4ce4-b198-230c1e541585.png)

### Saved Posts Page

This page is rendered to allow users to view the posts that they have saved. This method can be invoked multiple times.

![SavedPostsPage](https://user-images.githubusercontent.com/93796656/201839083-b9a4e42e-eabf-4070-92fb-be1bd139392e.png)

### Post Tweet Pop-up

This pop-up is rendered to allow users to create tweets. This method can be invoked multiple times.

![PostTweetPop-Up](https://user-images.githubusercontent.com/93796656/198607314-063383e6-a00c-4bf2-bc00-33dd12e7625f.png)

### Tweet Homepage

On the tweet homepage users are able to interact will all posts as much as they'd like. Users can also view other users profiles to follow them and view the rest of their account relevant information. Another set of functionality is the suggested users functionality.

![Tweet HomePage](https://user-images.githubusercontent.com/93796656/198613493-191e23b8-abc0-4fca-a150-83297fefbed9.png)

### Wits Social Helper Bot

This pop-up is rendered to allow users to have access to an AI helper that they can converse with. This will allow users to access help and navigate the application better. This method can be invoked multiple times.

![HelperBot](https://user-images.githubusercontent.com/93796656/198609567-8906d067-ff40-4c21-9177-11a62fa08058.png)

### Explore Page

This page is rendered to allow users view all posts from all public users.

![SettingsPage](https://user-images.githubusercontent.com/93796656/195864995-4dd6baf5-787b-4ce4-b198-230c1e541585.png)

