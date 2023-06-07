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

## Use Case: User Registration

**Actor:** Unregistered User

**Basic Flow:**

1. User provides all necessary information and sets a password.
2. System sends a verification email with a code or link.
3. User verifies their email.
4. System redirects the user to the home page.

**Alternate Flows:**

1. User cannot leave any field empty.
2. User cannot provide an incorrect email, as it will prevent them from receiving the verification code or link.

**Post-condition:** The user remains logged in until they log out themselves.

## Use Case: Account and Password Recovery

**Actor:** Registered User

**Pre-condition:** User must be a registered user for this section to work.

**Basic Flow:**

1. User provides their email and username to find their account.
2. System sends a verification email.
3. User verifies their email.
4. User sets a new password and logs in again.

**Alternate Flows:**

1. If the user forgets both their email and username, they will lose their account.
2. If the system fails to find the account after providing both email and username, it sends an "account not found" notification.
3. Users cannot change their password or recover their accounts without email verification.

## Use Case: Chat System

**Actor:** Registered User

**Pre-condition:** User must have an account that is logged in to the system.

**Basic Flow:**

1. Sender composes a message.
2. Sender sends the message.
3. Receiver receives the message.
4. Receiver responds to the message.
5. Conversation continues.
6. Users receive notifications and real-time updates.
7. Users exit the chat system.

**Alternate Flows:**

1. If the sender or receiver enters invalid contact information, the system displays an error message and prompts them to provide correct information.
2. In case of network failure, the system displays a notification to inform the user and attempts to reconnect automatically once the network is available.
3. The chat system may incorporate additional features such as message search, message archiving, or message prioritization based on specific requirements.

**Post-condition:**

1. Users can effectively communicate through text messages in real-time within a secure chat system.
2. The chat system securely stores message history for reference and review.

## Use Case: Online Presence

**Actor:** Registered User

**Pre-condition:** User must be logged into the system.

**Basic Flow:**

1. System displays the online status of users.
2. Other users can see the online status to determine whether a particular user is currently online or not.

**Post-condition:** Users can see the online status of other users, enabling them to determine their availability for communication.

## Use Case: Add Friend

**Actor:** Registered User

**Basic Flow:**

1. User sends a friend request to another user.
2. The other user receives the friend request and can accept or reject it.
3. If the friend request is accepted, both users become friends and can view each other's profiles and chat with each other.

**Post-condition:** Users can become friends with other users and vice-versa. A user can share their profile link so that people can become their friends.

## Use Case: View Chatlist and Friendlist

**Actor:** Registered User

**Pre-condition:** User must be logged into the system.

**Basic Flow:**

1. User views their chat list, which displays all ongoing conversations.
2. User selects a conversation from the chat list to continue messaging.
3. User views their friend list, which displays all accepted friend connections.

**Alternate Flows:**

1. If the user has no ongoing conversations, the chat list will be empty.
2. If the user has no accepted friend connections, the friend list will be empty.

**Post-condition:** Users can conveniently access and manage their chat conversations and friend connections.

## Use Case: User Profile

**Actor:** Registered User

**Pre-condition:** User must be logged into the system.

**Basic Flow:**

1. User views their own profile, which contains their basic information and profile picture.
2. User edits their profile information, such as name, bio, contact details, etc.
3. Users can upload or change their profile picture.

**Alternate Flows:**

1. If the user does not have a profile picture, a default image or placeholder may be displayed.
2. If the user encounters an error while saving the edited profile information, the system displays an error message and prompts the user to try again.

**Post-condition:** Users can view and manage their profiles, including personal information and profile pictures, allowing them to present themselves effectively within the system.

## Use Case: Create a Group

**Actor:** Registered User

**Pre-condition:** Users must be logged into the system.

**Basic Flow:**

1. Users navigate to the group creation section.
2. User provides the necessary details for creating a group, such as group name, description, and privacy settings.
3. User selects the members to be added to the group.
4. User creates the group.
5. System creates the group and assigns the user as the group administrator.
6. System sends notifications to the selected members about their inclusion in the group.
7. The created group is added to the user's group list.

**Alternate Flows:**

1. If the user does not provide the required details for group creation, the system displays an error message and prompts the user to provide the necessary information.
2. If the selected members are already part of the group, the system displays a message indicating that they are already members and does not add them again.
3. If the group creation process encounters an error, such as database failure or network issues, the system displays an error message and allows the user to retry.

**Post-condition:**

1. User successfully creates a new group and becomes the group administrator.
2. The group is added to the user's group list, and selected members receive notifications about their inclusion in the group.





 