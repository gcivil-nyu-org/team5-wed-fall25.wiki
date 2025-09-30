# High-Level Context Diagram
![high_level_context_diagram](images/high_level_context_diagram.png)

## User Personas
### Student

In our platform, students are NYC college and university students who need housing solutions and a marketplace for essential items. Students can register on CampusNest using their verified .edu email address, ensuring a trusted community. They can create and browse housing listings with filters for budget, location, and move-in dates. Students can also post and search for items in the marketplace section including furniture, textbooks, and electronics. The platform features a roommate matching system to help students find compatible living partners. After interactions, students can rate and review other users to build community trust. They can communicate safely through our in-app messaging system.

### Administrator

The administrator continuously moderates content by reviewing reported posts, messages, and user flags. They can suspend or disable accounts that violate platform policies and remove inappropriate housing or marketplace listings. The admin manages user reports and takes appropriate action on flagged content. They also handle appeals from users who feel they were wrongfully suspended. Administrators have full control over user management and can permanently ban repeat offenders.

### Moderator

Moderators assist administrators in maintaining platform quality and safety. They review reported content and can take action on inappropriate posts. Moderators monitor housing and marketplace listings for spam, scams, or policy violations. They can issue warnings to users for minor violations and escalate serious issues to administrators. Moderators help maintain community standards by ensuring listings meet quality requirements. Moderators can create and delete housing listings, review other users, and create their own profiles as they are also students on the platform.

### System

The system automatically verifies that users register with valid .edu domain email addresses, ensuring only legitimate NYC university students can access the platform. This automated verification is the foundational security layer that maintains the trusted community environment of CampusNest.

## Epics

### Managing Users - Administrator
Administrators can view all user accounts and their activity. They can suspend accounts that violate policies. Administrators can permanently ban repeat offenders. They can restore accounts that were wrongfully suspended. Admins can search users by email, name, or university affiliation.

User Stories:
*   As an administrator, I want to view user account details and activity.
*   As an administrator, I want to suspend accounts that violate our policies.
*   As an administrator, I want to permanently ban users with repeated violations.
*   As an administrator, I want to restore wrongfully suspended accounts.
*   As an administrator, I want to search for specific users quickly.

### Moderating Posts - Administrator/Moderator
Moderators can review reported posts and take appropriate action. They can remove listings that violate guidelines. Moderators can edit posts to remove inappropriate content while preserving legitimate information. They can pin important announcements for community awareness. Moderators can resolve user-generated issues and appeals.

User Stories:
*   As a moderator, I want to review reported posts.
*   As a moderator, I want to remove inappropriate listings.
*   As a moderator, I want to pin important announcements.
*   As a moderator, I want to resolve user-generated issues.
*   As a moderator, I want to view moderation history for context.

### Creating Housing Listing - Student/Moderator
Students can create housing listings by filling out a detailed form with information about their available room or sublet. The system authenticates and verifies that only students with verified .edu emails can post listings. Students can upload multiple photos of their space, which are stored securely in cloud storage. All listing data is validated to ensure accuracy and quality before being saved to the database. Once a listing is successfully created, students receive immediate confirmation on the platform and an email notification with a link to their live listing.

User Stories:
*   As a student, I want to fill out a form to create a housing listing so that I can advertise my room or sublet.
*   As the system, I want to verify that only authenticated students with verified .edu emails can create listings.
*   As the system, I want to validate all listing data to ensure quality and prevent errors.
*   As a student, I want my listing photos to be stored securely and load quickly.
*   As the system, I want to store all listing details in the database with references to image URLs.
*   As a student, I want to see confirmation that my listing was posted successfully.
*   As a student, I want to receive an email confirmation when my listing goes live.
*   As a student, I want clear error messages if my listing fails to post.

### Deleting Housing Listing - Moderator
Moderators can remove housing listings that violate platform policies or community guidelines. They can delete listings flagged as spam, scams, or inappropriate content. Moderators can provide reasons for deletion that are communicated to the listing owner. They can bulk delete multiple violating listings from the same user if necessary.

User Stories:
*   As a moderator, I want to delete housing listings that violate policies.
*   As a moderator, I want to provide deletion reasons to users.
*   As a moderator, I want to remove spam or scam listings quickly.
*   As a moderator, I want to bulk delete multiple violations from one user.

### Reviewing Other Users - Student/Moderator
Students can rate other users after completing transactions or roommate experiences. They can write reviews describing their experience with housing arrangements, marketplace transactions, or roommate compatibility. Students can view ratings and reviews of other users before engaging with them to make informed decisions.

User Stories:
*   As a student, I want to rate another user after our interaction.
*   As a student, I want to write a review about my experience.
*   As a student, I want to view other users' ratings before contacting them.
*   As a student, I want to see both positive and negative reviews for balanced perspective.

### Managing Profiles - Student/Moderator
Students can create and customize their personal profiles after registering on the platform. They can add a profile photo, write a bio, and specify their university affiliation to build trust within the community. Students can update their personal information including contact preferences and notification settings. They can set lifestyle preferences such as smoking habits, pet preferences, cleanliness standards, and sleep schedules to help with roommate matching. Students can also specify housing preferences including budget range and preferred neighborhoods. Privacy controls allow students to manage what information is visible to other users on the platform.

User Stories:
*   As a student, I want to create a profile with my basic information and photo so that others can learn about me.
*   As a student, I want to edit my profile information when my details change.
*   As a student, I want to set lifestyle preferences so I can find compatible roommates.
*   As a student, I want to specify my housing preferences including budget and location.
*   As a student, I want to control what information is visible to other users for privacy.
*   As a student, I want to display my university affiliation to build trust in the community.

### Registering and Authenticating Accounts - Student
Students can register on CampusNest by providing their .edu email address, name, and password. The system automatically verifies the .edu domain to ensure only legitimate university students can join. Students receive a verification email with a confirmation link to activate their account. Once verified, they can log into the platform using their email and password credentials. If students forget their password, they can reset it through a secure email verification process. The authentication system maintains session security and provides logout functionality.

User Stories:
*   As a student, I want to create an account using my .edu email address so that I can access the platform.
*   As a student, I want to verify my email so that my account becomes active.
*   As a student, I want to log into my account using my email and password.
*   As a student, I want to reset my password via email if I forget it.
*   As a student, I want to securely log out of my account when I'm done.

### Searching Housing - Student
Students can browse available housing using filters for price, neighborhood, move-in date, and room type. They can view detailed listing information including photos, descriptions, and amenities. Students can save their favorite listings for later review and compare multiple options side by side.

User Stories:
*   As a student, I want to browse available housing filtered by my budget and preferred location.
*   As a student, I want to view complete listing details including photos and amenities.
*   As a student, I want to save listings I'm interested in.
*   As a student, I want to filter by move-in dates that work for my schedule.

### Searching Marketplace - Student
Students can browse marketplace items by category such as furniture, electronics, or textbooks. They can search for specific items using keywords. Students can filter results by price range and condition. They can view detailed item information including photos and seller ratings.

User Stories:
*   As a student, I want to browse marketplace items by category.
*   As a student, I want to search for specific items I need.
*   As a student, I want to filter items by price range.
*   As a student, I want to see seller ratings before making contact.

### Finding Roommates - Student
Students can create a roommate profile with lifestyle preferences including smoking habits, pet preferences, cleanliness standards, and sleep schedules. They can browse potential roommates using compatibility filters. Students can view other users' roommate profiles to assess compatibility. They can express interest in potential roommates and start conversations.

User Stories:
*   As a student, I want to create a roommate profile with my lifestyle preferences.
*   As a student, I want to browse potential roommates filtered by compatibility.
*   As a student, I want to view detailed roommate profiles before reaching out.
*   As a student, I want to indicate interest in compatible roommates.

### Creating Marketplace Listing - Student
Students can post items for sale with descriptions, prices, and photos. They can categorize items as furniture, electronics, textbooks, or other essentials. Students can set the condition of items and specify pickup or delivery preferences. They can include contact information for interested buyers.

User Stories:
*   As a student, I want to post items for sale with photos and prices.
*   As a student, I want to categorize my items so buyers can find them easily.
*   As a student, I want to specify the condition of my item.
*   As a student, I want to set pickup or delivery preferences.

### Deleting Marketplace Listing - Student
Students can remove their marketplace listings once items are sold. They can delete listings that are no longer relevant or accurate. Students can mark items as sold before deletion to maintain their seller rating history. They receive confirmation when listings are successfully deleted.

User Stories:
*   As a student, I want to delete my listing when the item is sold.
*   As a student, I want to mark items as sold before deleting.
*   As a student, I want to remove outdated listings easily.
*   As a student, I want confirmation that my listing was deleted.

### Messaging Other Users - Student
Students can send messages to other users about listings or roommate inquiries. They can receive and respond to inquiries about their posts. Students can view their message history with other users. The messaging system provides a safe, monitored communication channel within the platform.

User Stories:
*   As a student, I want to message someone about their listing.
*   As a student, I want to receive and respond to messages about my posts.
*   As a student, I want to view my conversation history.
*   As a student, I want to report inappropriate messages.

### Automatically Verifying .edu Domain - System
The system automatically validates that email addresses used for registration belong to recognized .edu domains. It maintains a database of approved NYC university email domains. The system prevents registration attempts with invalid or non-educational email addresses. This automated check is the first line of defense in maintaining platform integrity.

User Stories:
*   As the system, I want to automatically verify .edu email domains during registration.
*   As the system, I want to reject invalid email domains immediately.
*   As the system, I want to maintain an updated list of NYC university domains.
*   As the system, I want to log failed verification attempts for security monitoring.

## User Stories for Registering and Authenticating Accounts

### As a student, I want to create an account using my .edu email address so that I can access the platform.
User Story: Students need a simple and secure way to join the CampusNest platform. By requiring a .edu email address, we ensure that only verified students can access our community, creating a trusted environment for housing and marketplace transactions.

Acceptance Criteria:
*   Registration form accepts only .edu email addresses
*   Form requires email, password, first name, and last name
*   Password must be at least 8 characters with one number
*   System prevents duplicate registration with same email
*   User receives verification email within 5 minutes
*   Account remains inactive until email is verified

Definition of Done:
*   Registration form is functional and validates .edu emails
*   Verification email is sent successfully
*   User data is stored securely in database
*   Passwords are stored securely
*   Error messages display for invalid inputs

### As a student, I want to verify my email so that my account becomes active.
User Story: Email verification ensures that students own the .edu email address they used for registration and helps prevent fake accounts from being created on the platform.

Acceptance Criteria:
*   Verification email contains unique confirmation link
*   Clicking link activates the account
*   User receives success message after verification
*   Verified status is updated in database
*   User can request new verification email if needed

Definition of Done:
*   Verification link works correctly
*   Account status changes from inactive to active
*   Success page displays after verification
*   Resend verification option is functional
*   Expired links show appropriate error message

### As a student, I want to log into my account using my email and password.
User Story: Students need a secure and simple way to access their CampusNest account to manage their listings and browse the platform.

Acceptance Criteria:
*   Login form accepts email and password
*   System validates credentials against database
*   Successful login redirects to dashboard
*   Failed login shows error message

Definition of Done:
*   Login functionality works correctly
*   Invalid credentials show error message
*   Unverified accounts cannot log in
*   Logout functionality is available

### As a student, I want to reset my password via email if I forget it.
User Story: Students who forget their password need a secure method to regain access to their account without compromising security.

Acceptance Criteria:
*   Forgot password link on login page
*   System sends reset email to registered address
*   Reset link expires after 1 hour
*   New password must meet security requirements
*   Old password becomes invalid immediately
*   Confirmation email sent after successful reset

Definition of Done:
*   Password reset flow works end-to-end
*   Reset emails are sent successfully
*   New password updates in database
*   Old password no longer works
*   Security requirements are enforced
*   All active sessions are terminated

### As a student, I want to edit my profile information including name and preferences.
User Story: Students need to update their profile information and preferences to better connect with potential roommates and maintain accurate account details.

Acceptance Criteria:
*   Edit profile page displays current information
*   Students can update name and basic info
*   Lifestyle preferences include smoking, pets, cleanliness
*   Housing preferences include budget range and location
*   Save button updates database
*   Success message confirms changes

Definition of Done:
*   Profile edit form loads current data
*   All fields update correctly in database
*   Validation works for all inputs
*   Success/error messages display appropriately
*   Changes reflect immediately on profile
