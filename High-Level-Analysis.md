![WhatsApp Image 2026-02-10 at 23 04 16](https://github.com/user-attachments/assets/82b9ac6c-9561-4333-9991-1ef2c3ec2090)

***

# User Personas

## User
In our program, users are college students and campus community members who want to explore and review dining options conveniently. Users can register on our platform and manage their personal profiles. They can browse restaurants based on preferences such as cuisine, price range, dietary restrictions, and ratings, while viewing detailed information including menu items, location, operating hours, and reviews. Users can also rate restaurants, leave feedback, and upload photos of their meals to help others make informed dining decisions. Users can share recommendations with friends too.
## Restaurant
In our program, Restaurants are partner stakeholders who use the platform to represent their brand, reach nearby students and campus community members, and actively manage their public presence. Restaurant owners or managers can register and log in to a dedicated business account, create and maintain a detailed restaurant profile with information such as description, cuisine type, price range, photos, location, and operating hours, and update this information as their menu or services evolve. They can respond directly to user reviews and feedback to address concerns, highlight improvements, and build trust with potential customers, while also using the platform’s messaging features to communicate with users for clarifications, special requests, or promotions. Restaurants can view the composite neighborhood score and related analytics to understand how they rank within their area, compare nearby neighborhoods, and identify opportunities to improve appeal (for example, hygiene, affordability, or cuisine diversity). Through these capabilities, Restaurants use the platform not only as a discovery channel, but as a management and engagement tool to maintain accurate information, foster relationships with diners, and stay competitive within their local dining ecosystem.
## Administrator
In our program, Admins are system managers responsible for maintaining platform integrity, accuracy, and performance. Admins authenticate users and restaurants to ensure secure access and prevent fraudulent activity. They oversee user and restaurant management, including moderating accounts and handling reports. Admins manage the data pipeline by integrating external datasets (such as NYC Open Data), monitoring system data flow, and ensuring data consistency across the platform. They recompute composite scores to maintain fair and unbiased restaurant rankings. Through these responsibilities, Admins ensure the platform remains trustworthy, transparent, and operational for all users and restaurant partners.

# Epics
## Register/Login
User story
As a user, I want to create an account, securely log in, reset my password if needed, and log out so that I can safely access and manage my personalized platform features.

Acceptance criteria
- Users can create an account by providing a valid email, username, and password.
- Users can log in using their registered credentials.
- Users can successfully log out from their account.
- Appropriate error messages are shown for invalid inputs or failed authentication attempts.

Definition of Done
- Account registration, login, password reset, and logout functionalities are fully implemented and tested.
- All forms include validation and display clear error/success messages.
- Passwords are stored securely using encryption or hashing.
- Unit tests passed.
- Code reviewed.
- Acceptance criteria met.