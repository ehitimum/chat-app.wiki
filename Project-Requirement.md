# Project Requirement:
## 1. User Authentication
A forum where the registered user will get authenticated for login.

**Actor**
1. Registered User.

**Pre-condition**
1. User must have an account for login to success.

**Baisc Flows**
1. User will provide his email or username and password to get recognized.
2. After login he will be redirected to the home page of the system.
3. After login he will remain logged in the system until he logout.

**Alternate Flows**
1. After creating a new account users do not need to log in. 
2. If the user provides the wrong input system will prevent his login.
3. They can't leave an input field empty.

**Post-condition**
1. System will remember the user's login information until they logged out.

## 2. User Registrations
A forum where an unregistered user will provide their information to get register or create a new account for them. 

**Actor**
1. Unregistered user

**Basic Flows**
1. The user will provide all necessary information and set the password.
2. After registering an email with a verification code or link will arrive.
3. After the email is verified user will be redirected to the home page. 

**Alternate Flows**
1. The user cant leave any field empty.
2. The user can't provide the wrong email as it will prevent him from getting the verification code or link.

**Post-condition**
1. The user will remain logged in until they log out themselves.

## 3. Account and Password Recovery
If the user forgets his password he can recover it using the password recovery. Same as he can recover his account too.

**Actor**
1. Registered User

**Pre-condition**
1. The user must be a registered user for this section to work.

**Basic Flows**
1. If the user forgets his password he can use his email and user name to find his account.
2. After the user verified his email again he can change set his new password and log in again.
3. If the user forgets his account he can provide his email and username to find his account and set a new password for it.

**Alternate Flows**
1. If the user forgets both his email and username he will lose his account.
2. If after providing both email and username fails to find the account then the system will send an account not found notification.
3. Without email verification users can't change the password or recover their account.


## 4. Chat System
A user can send messages to another user using it. 

**Actor**
1. Registered User

**Pre-condition**
1. Must have an account that is logged in to the system.

**Basic Flows**
1. Sender user composes a message
2. Sender user sends the message
3. Reciver user recives the message
4. Reciver user responds to the message
5. Conversation Continues
6. Notifications and Real-Time Updates
7. Exiting the Chat System

**Alternative Flows and Exceptions**

1. If the sender or receiver enters invalid contact information, the system displays an error message and prompts them to provide correct information.
2. In case of network failure, the system displays a notification to inform the user and attempts to reconnect automatically once the network is available.
3. The chat system may incorporate additional features such as message search, message archiving, or message prioritization based on specific requirements.

**Post-condition**
1. Users can effectively communicate through text messages in real time within a secure chat system.
2. The chat system securely stores message history for reference and review.
## 5. Online Presence
User will have a online status.

**Actor**
1. Registered User

**Pre-condition**
1. User must be logged into the system.

**Basic Flow**

1. The system displays the online status of users.
2. Other users can see the online status to determine whether a particular user is currently online or not.

**Post-condition**
1. Users can see the online status of other users, enabling them to determine their availability for communication.

## 6. AddFriend
A user can become friends with other users and vice-versa. A user can share his profile link so that people can become his friends.

## 7. View Chatlist and friendlist
User can view their Chat list and friend list.

**Actor**
1. Registered User

**Pre-condition**
1. User must be logged into the system.

**Basic Flow**

1. User can view their chat list, which displays all ongoing conversations.
2. User can select a conversation from the chat list to continue messaging.
3. User can view their friend list, which displays all accepted friend connections.

**Alternate Flows**

1. If the user has no ongoing conversations, the chat list will be empty.
2. If the user has no accepted friend connections, the friend list will be empty.

**Post-condition**
1. Users can conveniently access and manage their chat conversations and friend connections.

## 8. User Profile
A user has a profile that consists of his basic information and his profile picture.

**Actor**
1. Registered User

**Pre-condition**
1. User must be logged into the system.

**Basic Flow**

1. User can view their own profile, which contains their basic information and profile picture.
2. User can edit their profile information, such as name, bio, contact details, etc.
3. Users can upload or change their profile picture.

**Alternate Flows**

1. If the user does not have a profile picture, a default image or placeholder may be displayed.
2. If the user encounters an error while saving the edited profile information, the system displays an error message and prompts the user to try again.

**Post-condition**
1. Users can view and manage their profiles, including personal information and profile pictures, allowing them to present themselves effectively within the system.

## 9. Users can Create a Group
The user can Create a Group with their friends.

**Actor**
1. Registered User

**Pre-condition**
1. Users must be logged into the system.

**Basic Flow**

1. Users navigate to the group creation section.
2. A user provides the necessary details for creating a group, such as group name, description, and privacy settings.
3. The user selects the members to be added to the group.
4. User creates the group.
5. The system creates the group and assigns the user as the group administrator.
6. The system sends notifications to the selected members about their inclusion in the group.
7. The created group is added to the user's group list.

**Alternate Flows**

1. If the user does not provide the required details for group creation, the system displays an error message and prompts the user to provide the necessary information.
2. If the selected members are already part of the group, the system displays a message indicating that they are already members and does not add them again.
3. If the group creation process encounters an error, such as database failure or network issues, the system displays an error message and allows the user to retry.

**Post-condition**
1. Users successfully creates a new group and becomes the group administrator. The group is added to the user's group list, and selected members receive notifications about their inclusion in the group.




 