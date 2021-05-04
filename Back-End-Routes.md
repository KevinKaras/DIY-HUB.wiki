# Back-End API Routes

## Home Page:

A user can view all the posts from other users.

**GET** `/api/users` 


## Sign Up Page:

A user can submit a form to sign up for the website as an account

**POST** `/api/signup`


## Login Page:

A user can submit a form to login to an existing account.

**POST** `/api/login`


## Profile Page:

A user can view their own profile, or the profile of other users. The user can delete their profile if need be.

**GET** `/api/profile`

**DELETE** `/api/profile`


## Post Creation Page:

A user can create a post if they are logged in.

**POST** `/api/create`


## Post View Page:

A user can examine a post in depth and read through the entire instructions.

**GET** `/api/posts/<:id>`

**POST** `/api/posts/<:id>`