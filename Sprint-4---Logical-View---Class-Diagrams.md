In the below class diagram it can be seen that for out User table we have allocated a unique userID per user which is stored as a record with the users username, email, full name, as well as a list of all users followed by the account and following the account.
Furthermore, this Users table is then linked to 3 other tables via the userID.
The 5 tables being for bio, posts, quacks/tweets, profile pictures and saved posts.
1. The Bio table stored the default bio as well as links it to the user allowing for future implementation of changing the bio.

2. The ProfilePicture table stored the uri for selected profile pic allowing for it to be displayed and/or changed.

3. The Posts table stored all the data required for a user post as well as its relevant interactions. It store the tweet/quack itself, the amount of likes and all comments on a specific post.

4. The Quacks table stored all the data required for a user tweet as well as its relevant interactions. It store the images uri, the caption, the amount of likes and all comments on a specific post.

5. The SavedPosts table stored all the data in regards to a users saved posts. It stores the users ID and the saved posts ID. This is then linked to the posts table where the relevant posts information can be read and retrieved.

![Class Diagram drawio](https://user-images.githubusercontent.com/93796656/198584907-c7410adb-b7d4-4100-80cc-b842a53d51c1.png)
