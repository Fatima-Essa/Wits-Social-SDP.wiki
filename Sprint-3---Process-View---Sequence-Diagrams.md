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

![HomePage-4](https://user-images.githubusercontent.com/93796656/201836151-c4c1a699-1410-4eca-b171-cd967f25dca6.png)

### Profile Page

Here users can view the amount of followers they have obtained and the amount they follow. Users can upload profile pictures and view their posts as well as interact with their posts. Users can also view who are their followers/following.

![ProfilePage](https://user-images.githubusercontent.com/93796656/195863833-6ab5c890-7849-4ac8-9ecb-ac013d9ffe00.png)

### Settings Page

This page is rendered to allow users to change their bio and their full name.

![SettingsPage](https://user-images.githubusercontent.com/93796656/195864995-4dd6baf5-787b-4ce4-b198-230c1e541585.png)

### Saved Posts Page

This page is rendered to allow users to view the posts that they have saved. This method can be invoked multiple times.

![SavedPostsPage](https://user-images.githubusercontent.com/93796656/195862193-9896c0b1-309c-4e7a-aa9a-3847bb6313c9.png)
