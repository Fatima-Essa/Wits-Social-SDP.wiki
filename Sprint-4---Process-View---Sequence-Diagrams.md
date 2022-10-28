### The Registration and Login Process

In order to use the application a user must be logged in. The user has the choice go logging in on the first page or clicking the registration button which will take them to a registration page.

On the login page the user may enter their details, if these are valid and the user has validated their email, the user will be redirected to the home page. If the user has not validated their email this will first occur and then the user will be taken to the homepage. Alternatively the user may click the "forgot password button" which will bring them to the forgot password pop-up. Here they will be prompted to enter their email address. If a user with that email address exist then they will be sent an email with a link allowing them to reset their password(the link sent also contains an authentication token). After entering a new password the user will be redirected to the login page and will also receive an email notifying them of the change.

On the registration page the user can enter their details and click the register button. If anything goes wrong with the registration, for example if the users username has already been taken, then the user will be notified of this. If the registration is successful the user will be redirected to the login page where they will have to login and validate their email.

![SequenceDiagram](https://user-images.githubusercontent.com/93796656/188800767-c709c55b-2a19-4bc8-aae6-3c6e4fc61c76.svg)

**Once logged in various processes can take place. These processes have been split up into smaller sequence diagrams for better understanding.**

### Profile Page

Here users can view the amount of followers they have obtained and the amount they follow. Users can upload profile pictures and view their posts as well as interact with their posts. Users can also view who are their followers/following.

![ProfilePage](https://user-images.githubusercontent.com/93796656/195863833-6ab5c890-7849-4ac8-9ecb-ac013d9ffe00.png)

### Homepage

On the homepage users are able to interact will all posts as much as they'd like. Users can also view other users profiles to follow them and view the rest of their account relevant information. Finally, users are able to select and change the background colour of the posts homepage.

![HomePage](https://user-images.githubusercontent.com/93796656/198611582-bbf12c45-9de7-4389-bdc3-4fb8f4c80d9b.png)

### Post Pop-up

This pop-up is rendered to allow users to create posts with captions. This method can be invoked multiple times.

![PostPop-Up](https://user-images.githubusercontent.com/93796656/192206167-43e9b248-efa6-44b5-be59-b5e439c96d07.png)

### Saved Posts Page

This page is rendered to allow users to view the posts that they have saved. This method can be invoked multiple times.

![SavedPostsPage](https://user-images.githubusercontent.com/93796656/195862193-9896c0b1-309c-4e7a-aa9a-3847bb6313c9.png)

### Settings Page

This page is rendered to allow users to change their bio and their full name.

![SettingsPage](https://user-images.githubusercontent.com/93796656/195864995-4dd6baf5-787b-4ce4-b198-230c1e541585.png)

### Explore Page

This page is rendered to allow users view all posts from all public users.

![SettingsPage](https://user-images.githubusercontent.com/93796656/195864995-4dd6baf5-787b-4ce4-b198-230c1e541585.png)

### Tweet Homepage

On the tweet homepage users are able to interact will all posts as much as they'd like. Users can also view other users profiles to follow them and view the rest of their account relevant information. Another set of functionality is the suggested users functionality.

![Tweet HomePage](https://user-images.githubusercontent.com/93796656/198613493-191e23b8-abc0-4fca-a150-83297fefbed9.png)

### Post Tweet Pop-up

This pop-up is rendered to allow users to create tweets. This method can be invoked multiple times.

![PostTweetPop-Up](https://user-images.githubusercontent.com/93796656/198607314-063383e6-a00c-4bf2-bc00-33dd12e7625f.png)

### Wits Social Helper Bot

This pop-up is rendered to allow users to have access to an AI helper that they can converse with. This will allow users to access help and navigate the application better. This method can be invoked multiple times.

![HelperBot](https://user-images.githubusercontent.com/93796656/198609567-8906d067-ff40-4c21-9177-11a62fa08058.png)

