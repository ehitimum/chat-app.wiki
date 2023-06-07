# Project Requirement:
## 1. User Authentication
A forum where the registered user will get authenticated for login.

**Actor:** Registered User

**Pre-condition:** User must have an account for successful login.

**Basic Flow:**
1. User provides their email or username and password for authentication.
2. System verifies the provided credentials.
3. If the credentials are valid, the user is redirected to the home page of the system.
4. The user remains logged in until they manually log out.

**Alternate Flows:**
1. If the user has just created a new account, they do not need to log in separately.
2. If the user provides incorrect credentials, the system prevents login and displays an error message.
3. The user cannot leave any input field empty.

**Post-condition:** The system remembers the user's login information until they log out.

## 2. User Registration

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

## 3. Account and Password Recovery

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

## 4. Chat System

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
2. The chat system securely stores message history for reference and review.user

## 5. Online Presence

**Actor:** Registered User

**Pre-condition:** User must be logged into the system.

**Basic Flow:**

1. System displays the online status of users.
2. Other users can see the online status to determine whether a particular user is currently online or not.

**Post-condition:** Users can see the online status of other users, enabling them to determine their availability for communication.

## 6. Add Friend

**Actor:** Registered User

**Pre-conditions:** Both users who knows each other and uses this software can become friends with this method.

**Basic Flow:**

1. User can share a personalized barcode with another user.
2. If the other person scans the code both users will become friends and can view each other's profiles and chat with each other.
3. Additionally they can become friends through sharing their own add friend link.

## 7. View Chatlist and Friendlist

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

## 8. Update Profile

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

## 9. Create a Group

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


## 10. Block User

**Actor:** Registered User

**Pre-condition:** User must be logged into the system.

**Basic Flow:**

1. User goes to the chat conversation with the user they want to block.
2. System adds the blocked user to the user's block list.
3. System prevents the blocked user from sending messages to the user.
4. System removes the blocked user from the user's chat list and friend list.
5. System notifies the blocked user that they have been blocked by the user.

**Alternate Flows:**

1. If the user clicks on the "Block User" button by mistake, they can click on the "Unblock User" button to undo the block action.
2. If the user encounters an error while blocking the user, such as network failure or database error, the system displays an error message and allows the user to retry.

**Post-condition:** User can block another user, preventing them from sending messages and removing them from the user's chat list and friend list. The blocked user receives a notification that they have been blocked by the user.

## 11. Chat Histry

**Pre-conditions:** 
1. To have a chat history user first needs to chat with someone.

**Basic Flows:**
1. All chat history of uses and groups is saved in a different server.
2. User can delete their chat history.
3. They can also delete their own individual single chats.

**Alternate Flows:**
1. User can't delete a chat which has exceeded the time limit.
 

