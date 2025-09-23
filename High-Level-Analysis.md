# High-Level Context Diagram
![high_level_context_diagram](images/High_level_context_diagram.png)
## User Personas

### Student

In our platform, students are NYC college and university students who need housing solutions and a marketplace for essential items. Students can register on CampusNest using their verified .edu email address, ensuring a trusted academic community. They can create and browse housing listings with filters for budget, location, and move-in dates. Students can also post and search for items in the marketplace section including furniture and electronics. After interactions, students can rate and review other users to build community trust. They can report suspicious content or inappropriate behavior and communicate safely through our in-app messaging system.

### Administrator

The administrator continuously moderates content by reviewing reported posts, messages, and user flags. They can suspend or disable accounts that violate platform policies and remove inappropriate housing or marketplace listings. The admin manages user reports and takes appropriate action on flagged content. They also handle appeals from users who feel they were wrongfully suspended.

### Moderator

Moderators assist administrators in maintaining platform quality and safety. They review reported content and can take action on inappropriate posts. Moderators monitor housing and marketplace listings for spam, scams, or policy violations. They can issue warnings to users for minor violations and escalate serious issues to administrators. Moderators help maintain community standards by ensuring listings meet quality requirements. They also respond to user inquiries and provide support for common issues.

## Epics

### Account Registration & Management - Student

Students can register on CampusNest by providing their .edu email address, name, and password. They can verify their account through email confirmation. Students can log into the platform using their credentials. They can reset their password if forgotten through email verification. Students can edit their profile including personal information and preferences.

User Stories:

*   As a student, I want to create an account using my .edu email address so that I can access the platform.
    
*   As a student, I want to verify my email so that my account becomes active.
    
*   As a student, I want to log into my account using my email and password.
    
*   As a student, I want to reset my password via email if I forget it.
    
*   As a student, I want to edit my profile information including name and preferences.
    

### CRUD and Browse Housing Info - Student

Students can create housing listings with details like rent, location, room type, and availability dates. They can browse available housing using filters for price, neighborhood, and move-in date. Students can view detailed listing information including photos and descriptions. They can update their own listings with new information. Students can delete their listings once housing is found.

User Stories:

*   As a student, I want to create a housing listing with rent and location details.
    
*   As a student, I want to browse available housing filtered by my budget and preferred location.
    
*   As a student, I want to view complete listing details including photos and amenities.
    
*   As a student, I want to update my listing when details change.
    
*   As a student, I want to delete my listing when I find a tenant.
    

  
  
  
  

### CRUD and Browse Marketplace Info - Student

Students can post items for sale with descriptions, prices, and photos. They can browse marketplace items by category such as furniture, electronics, or textbooks. Students can search for specific items using keywords. They can update their item listings with new prices or details. Students can mark items as sold when transactions are complete.

User Stories:

*   As a student, I want to post items for sale with photos and prices.
    
*   As a student, I want to browse marketplace items by category.
    
*   As a student, I want to search for specific items I need.
    
*   As a student, I want to update my item listing details.
    
*   As a student, I want to mark my items as sold.
    

### Rate and Review Other Users - Student

Students can rate other users after completing transactions or roommate experiences. They can write reviews describing their experience. Students can view ratings and reviews of other users before engaging with them.

User Stories:

*   As a student, I want to rate another user after our interaction.
    
*   As a student, I want to write a review about my experience.
    
*   As a student, I want to view other users' ratings before contacting them.
    

### In-app Messaging - Student

Students can send messages to other users about listings. They can receive and respond to inquiries about their posts. Students can view their message history with other users.

User Stories:

*   As a student, I want to message someone about their listing.
    
*   As a student, I want to receive and respond to messages about my posts.
    
*   As a student, I want to view my conversation history.
    

  
  
  
  

### Report and Flags - Student

Students can report inappropriate content or suspicious behavior. They can flag listings that appear to be scams. Students can report users who violate platform policies.

User Stories:

*   As a student, I want to report inappropriate content.
    
*   As a student, I want to flag suspicious listings.
    
*   As a student, I want to report users who violate policies.
    
*   As a student, I want to block users who are bothering or harassing me
    

### User Management - Administrator

Administrators can view all user accounts and their activity. They can suspend accounts that violate policies. Administrators can permanently ban repeat offenders. They can restore accounts that were wrongfully suspended.

User Stories:

*   As an administrator, I want to view user account details and activity.
    
*   As an administrator, I want to suspend accounts that violate our policies.
    
*   As an administrator, I want to permanently ban users with repeated violations.
    
*   As an administrator, I want to restore wrongfully suspended accounts.
    

### User Authentication - Administrator

Administrators verify that users have valid .edu email addresses. They manage the list of approved educational institutions. Administrators can manually verify special cases.

User Stories:

*   As an administrator, I want to verify users have valid .edu emails.
    

### Moderate Posts - Administrator/Moderator

Moderators can review reported posts and take appropriate action. They can remove listings that violate guidelines. Moderators can edit posts to remove inappropriate content. They can pin important announcements.

User Stories:

*   As a moderator, I want to review reported posts.
    
*   As a moderator, I want to remove inappropriate listings.
    
*   As a moderator, I want to pin important announcements.
    
*   As a moderator, I want to resolve user generated issues.
    

### Moderate Users - Administrator/Moderator

Moderators can issue warnings to users for minor violations. They can temporarily restrict user privileges. Moderators can escalate serious issues to administrators.

User Stories:

*   As a moderator, I want to issue warnings for minor violations.
    
*   As a moderator, I want to escalate serious issues to administrators.
    

## User Stories for Account Registration & Management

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
