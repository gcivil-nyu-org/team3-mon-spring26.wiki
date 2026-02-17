# High-Level Context Diagram
<img width="498" height="662" alt="usecase_diagram" src="https://github.com/user-attachments/assets/85190ed9-44e4-45d1-84c5-55473c26a805" />

***

# User Personas

## User
In our program, users are college students and campus community members who want to explore and review dining options conveniently. Users can register on our platform and manage their personal profiles. They can browse restaurants based on preferences such as cuisine, price range, dietary restrictions, and ratings, while viewing detailed information including menu items, location, operating hours, and reviews. Users can also rate restaurants, leave feedback, and upload photos of their meals to help others make informed dining decisions. Users can share recommendations with friends too.
## Restaurant
In our program, Restaurants are partner stakeholders who use the platform to represent their brand, reach nearby students and campus community members, and actively manage their public presence. Restaurant owners or managers can register and log in to a dedicated business account, create and maintain a detailed restaurant profile with information such as description, cuisine type, price range, photos, location, and operating hours, and update this information as their menu or services evolve. They can respond directly to user reviews and feedback to address concerns, highlight improvements, and build trust with potential customers, while also using the platform’s messaging features to communicate with users for clarifications, special requests, or promotions. Restaurants can view the composite neighborhood score and related analytics to understand how they rank within their area, compare nearby neighborhoods, and identify opportunities to improve appeal (for example, hygiene, affordability, or cuisine diversity). Through these capabilities, Restaurants use the platform not only as a discovery channel, but as a management and engagement tool to maintain accurate information, foster relationships with diners, and stay competitive within their local dining ecosystem.
## Administrator
In our program, Admins are system managers responsible for maintaining platform integrity, accuracy, and performance. Admins authenticate users and restaurants to ensure secure access and prevent fraudulent activity. They oversee user and restaurant management, including moderating accounts and handling reports. Admins manage the data pipeline by integrating external datasets (such as NYC Open Data), monitoring system data flow, and ensuring data consistency across the platform. They recompute composite scores to maintain fair and unbiased restaurant rankings. Through these responsibilities, Admins ensure the platform remains trustworthy, transparent, and operational for all users and restaurant partners.

# Epics
## Register/Login - User / restaurant / Admin
Users can create accounts, securely log in, and manage their credentials to access personalized platform features.
Restaurants have dedicated business accounts that allow them to securely access management features on the platform. Restaurant owners or managers can sign up using their business email and create credentials, then log in to manage their profiles, reviews, and communication. They can also recover access if they forget their password and apply extra security when necessary.
Admins have secure administrative accounts that provide elevated access to platform governance and system management tools. Administrative access is restricted, verified, and protected with enhanced security controls to prevent unauthorized system manipulation.
- As a user, I want to be able to create an account by providing my email, username, and password so that I can access the platform.
- As a user, I want to log into my account using my credentials so that I can access my preferences and saved data.
- As a user, I want to reset my password via email so that I can regain access if I forget it.
- As a user, I want to log out of my account so that my information stays secure on shared devices.
- As a restaurant, I want to sign up for a business account using a business email, restaurant name, and password so that I can manage my restaurant on the platform.
- As a restaurant, I want to log into my account using my credentials so that I can access my restaurant dashboard.
- As a restaurant, I want to reset my password via email if I forget it so that I can regain access to my account.
- As a restaurant, I want to update my login credentials (password, recovery email) so that my account remains secure.
- As a restaurant, I want to log out of my account from any device so that unauthorized users cannot access my dashboard.
- As an Admin, I want to log into a secure administrative account so that I can access system management features.
- As an Admin, I want enhanced authentication measures (e.g., multi-factor authentication) so that administrative access is highly secure.
- As an Admin, I want to manage or revoke access to administrative accounts so that only authorized personnel can control the platform.
- As an Admin, I want to review login activity across user and restaurant accounts so that suspicious behavior can be detected and addressed.

## Preferences & Personalization - User
Users can create and manage their taste preferences so the system can tailor results and recommendations.
- As a user, I want to create a preference profile so the system understands my tastes.
- As a user, I want to update my preferences anytime so recommendations stay relevant.
- As a user, I want to view my saved preferences so I can understand how recommendations are generated.

## Search, Discovery & Comparison - User
Users can explore restaurants and compare options to make informed dining decisions.
- As a user, I want to search for restaurants so I can find places to eat.
- As a user, I want to compare neighborhoods so I can decide the best area to dine in.
- As a user, I want to view restaurant composite scores so I can evaluate quality quickly.

## Recommendations - User
Users receive personalized suggestions based on their preferences and activity.
- As a user, I want to get personalized restaurant recommendations so I can discover new places.
- As a user, I want recommendations to improve over time based on my activity so they become more accurate.

## Reviews, Ratings & Feedback - User
Users can share their experiences to help others make better decisions and contribute to the community.
- As a user, I want to rate restaurants so I can express my satisfaction level.
- As a user, I want to write reviews so I can describe my experience in detail.
- As a user, I want to edit or delete my reviews so I can correct mistakes or update opinions.

## Communication & Social Interaction - User
Users can communicate with restaurants and others to enhance their dining experience.
- As a user, I want to chat with restaurants so I can ask questions or get more information.
- As a user, I want to chat with friends so we can plan dining together.

## CRUD Restaurant Profile – Restaurant
Restaurants can create and maintain a rich, accurate profile so that users see up‑to‑date information when choosing where to dine. The restaurant profile includes core details such as name, location, cuisine type, price range, operating hours, contact information, and photos. Restaurant owners can update their information as their menu, branding, or hours change, and can remove outdated content to keep the page clean and trustworthy.
As a restaurant, I want to create a restaurant profile with basic information (name, address, cuisine, price range, contact details) so that users can discover my business.
- As a restaurant, I want to upload and update photos of my restaurant and dishes so that my page looks appealing and informative.
- As a restaurant, I want to edit my profile details (description, location, business hours, phone number, website) so that my information stays current.
- As a restaurant, I want to mark certain fields as temporarily unavailable (e.g., closed for renovation) so users are not misled.
- As a restaurant, I want to deactivate or delete my restaurant profile if I no longer wish to appear on the platform.

## Respond to User Reviews – Restaurant
A business account allows restaurants to engage with customer feedback and manage their reputation on the platform. Restaurants can read individual reviews and overall ratings, understand recurring issues or compliments, and respond publicly to show that they are listening and improving. This two‑way interaction helps build trust and encourages more constructive feedback from diners.
- As a restaurant, I want to see all reviews and ratings left by users so that I can understand customer satisfaction and pain points.
- As a restaurant, I want to respond publicly to user reviews so that I can clarify issues, thank customers, and demonstrate good customer service.
- As a restaurant, I want to view a history of my responses so I can track how I have addressed user feedback over time.

## Communication with Users – Restaurant
Restaurants can communicate directly with users to answer questions, handle special requests, and share important updates. This communication channel may include messaging or chat features that support one‑to‑one conversations, enabling restaurants to personalize service for students and community members. By staying responsive, restaurants can strengthen relationships with diners and encourage repeat visits.
- As a restaurant, I want to send and receive messages from users so that I can answer questions about menu items, reservations, or dietary needs.
- As a restaurant, I want to view past conversations with a user so that I have context for ongoing interactions.
- As a restaurant, I want to control my communication settings (e.g., enable/disable messages, set office hours for replies) so that expectations around response times are clear.
- As a restaurant, I want to receive notifications when I get a new message so that I can respond promptly.

## View Composite Score – Restaurant and User
Restaurants can view their composite neighborhood and restaurant scores, which summarize factors such as availability, affordability, cuisine diversity, and hygiene. By seeing how they rank in their neighborhood and across the city, restaurants can understand their competitive position and identify areas where improvement could attract more users. Visualizations and breakdowns help them interpret why they received a particular score.
- As a restaurant, I want to view my restaurant’s composite score so that I can understand how my business is evaluated on the platform.
- As a restaurant, I want to see a breakdown of the score components (e.g., hygiene, affordability, availability, cuisine diversity) so that I know which areas are strong or weak.
- As a restaurant, I want to compare my score with the average score in my neighborhood so that I can see how I perform relative to nearby competitors.
- As a restaurant, I want to view how my score changes over time so that I can track the impact of improvements I make.
- As a restaurant, I want to read explanations or insights attached to the score so that I understand what actions might help me improve it.

## Authentication & Access Control – Administrator
Admins are responsible for maintaining secure access across the platform. While users and restaurants can create and manage their own credentials, Admins oversee authentication policies and intervene when necessary to prevent misuse, fraud, or unauthorized access. This includes reviewing suspicious login activity, approving business accounts where verification is required, and enforcing access controls across the system.

- As an Admin, I want to verify restaurant business accounts so that only legitimate businesses can operate on the platform.
- As an Admin, I want to suspend or deactivate accounts that violate platform policies so that misuse is prevented.
- As an Admin, I want to monitor authentication logs so that suspicious behavior can be detected early.
- As an Admin, I want to enforce security rules (e.g., mandatory password reset) so that platform access remains protected.


## User & Restaurant Management – Administrator
Admins oversee the lifecycle and behavior of user and restaurant accounts to maintain community standards and data integrity. They act as moderators and governance controllers, ensuring that content, profiles, and interactions comply with platform policies. This oversight function protects users, supports fair competition among restaurants, and preserves platform credibility.

- As an Admin, I want to review flagged accounts or reported content so that inappropriate behavior can be addressed.
- As an Admin, I want to edit or correct inaccurate restaurant information so that users are not misled.
- As an Admin, I want to remove fraudulent reviews or spam content so that ratings remain trustworthy.
- As an Admin, I want to view account history and activity logs so that moderation decisions are evidence-based.

## Data Pipeline & System Data Management – Administrator
Admins manage the underlying data infrastructure that powers the platform. This includes overseeing ingestion of external datasets (such as NYC Open Data), validating internal system data, and ensuring consistency across databases. Reliable data management ensures that recommendations, search results, and composite scores are accurate and up to date.

- As an Admin, I want to trigger or monitor external data imports so that restaurant data remains current.
- As an Admin, I want to detect and resolve data inconsistencies so that system outputs remain accurate.
- As an Admin, I want to view the status of data processing jobs so that technical failures are addressed quickly.
- As an Admin, I want to audit data updates so that changes can be traced and validated.

## Composite Score Governance – Administrator
Admins oversee the fairness and transparency of the composite scoring system used to evaluate restaurants and neighborhoods. While scores are algorithmically generated, Admins ensure that recalculations occur when necessary and that scoring inputs are valid and unbiased. This governance function protects the credibility of rankings and reinforces user trust.

- As an Admin, I want to recompute composite scores when data changes so that rankings reflect current information.
- As an Admin, I want to validate the scoring logic and weight distribution so that evaluations remain fair.
- As an Admin, I want to maintain historical score records so that trends can be audited over time.
- As an Admin, I want to investigate anomalies in scoring so that manipulation or errors can be corrected.

## System Monitoring & Platform Integrity – Administrator
Admins are responsible for ensuring overall system reliability and operational performance. This includes monitoring platform health, identifying technical failures, and ensuring that user-facing features remain functional. By maintaining system integrity, Admins safeguard the user and restaurant experience.

- As an Admin, I want to monitor system performance metrics so that downtime or slow responses can be addressed.
- As an Admin, I want to receive alerts for system errors so that issues are resolved promptly.
- As an Admin, I want to review audit logs of key system actions so that transparency and accountability are maintained.