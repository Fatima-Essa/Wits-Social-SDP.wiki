In order to use the application a user must be logged in. The user has the choice go logging in on the first page or clicking the registration button which will take them to a registration page.

On the login page the user may enter their details, if these are valid and the user has validated their email, the user will be redirected to the home page. If the user has not validated their email this will first occur and then the user will be taken to the homepage. Alternatively the user may click the "forgot password button" which will bring them to the forgot password pop-up. Here they will be prompted to enter their email address. If a user with that email address exist then they will be sent an email with a link allowing them to reset their password(the link sent also contains an authentication token). After entering a new password the user will be redirected to the login page and will also receive an email notifying them of the change.

On the registration page the user can enter their details and click the register button. If anything goes wrong with the registration, for example if the users username has already been taken, then the user will be notified of this. If the registration is successful the user will be redirected to the login page where they will have to login and validate their email.

On the homepage there will be a navigation bar where the user can switch between pages. The profile page is the only page that has any functionality currently. On the profile page the user can view their information as well as create/update a bio.
The user can also logout on the profile page

![SequenceDiagram](https://user-images.githubusercontent.com/93796656/188800767-c709c55b-2a19-4bc8-aae6-3c6e4fc61c76.svg)
