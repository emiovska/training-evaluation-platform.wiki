# Training Evaluation Platform

Training Evaluation Platform is a simple project for managing process of training evaluation. 
We keep records for user profiles, and records for training. Each user can see list of training according to his level, which means that he can see training for same or lower level. After checking description, he can send request to trainer, to visit training. If request is approved, after visiting training, to the user profile will be added list of skills of that training, and a rating given by trainer, even a cup if rating is 4/5 stars.


## User

Every user have a self profile, with personal info: username, password, first name, last name, role (USER, TRAINER, ADMIN), level (JSE, SE, SSE, TL), profile picture, list of skills, a list of training ratings, of the training that user finished and unique id.

### Sign up
At first, user need to sign up. For registration of new user, required information are username, password, first name and last name, ID is auto generated. Default role value is USER, and default level value is JSE.

### Sign in
For using any service, user need to be signed in. With entering username and password, Baerer token is generated

### Update
After is signed in, USER can change its own data. Also, ADMIN and TRAINER can change its personal data and data of users.

### Delete
User can be deleted only by ADMIN.


## Training

Every training have a name, description, trainer, level which is competent for and list of skills that will be learned after visiting that training.
For using any of the services, user need to be signed in

### Create new training
New training can be created only if signed user is TRAINER. The training must contain Name and Level property, Description is optional. As a Trainer is set, the one who is creating the training.

### Update
Training data can be changed by ADMIN, or TRAINER of that training

### Delete
Training can be deleted by ADMIN, or TRAINER of that training
