In the below class diagram it can be seen that for out User table we have allocated a unique userID per user which is stored as a record with the users username, email, full name, as well as a list of all users followed by the account and following the account.
Furthermore, this Users table is then linked to 3 other tables via the userID.
The 3 tables being for bio, posts and profile pictures.\
The Bio table stored the default bio as well as links it to the user allowing for future implementation of changing the bio.
The ProfilePicture table stored the uri for selected profile pic allowing for it to be displayed and/or changed.
Lastly, the Posts table stored all the data required for a user post as well as its relent interactions. It store the images uri, the caption, the amount of likes and all comments on a specific post.

![Class Diagram drawio](https://user-images.githubusercontent.com/93796656/192198466-944c68b3-b5e8-4d94-9e6c-4204d7349350.png)
