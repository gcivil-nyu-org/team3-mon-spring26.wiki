# High-Level Context Diagram
![high_level_context_diagram](https://github.com/user-attachments/assets/ff89f1c6-6a7b-4bd4-8e09-1cd48f8b3781)


***

# User Personas

## User
In our program, users are college students and campus community members who want to explore and review dining options conveniently. Users can register on our platform and manage their personal profiles. They can browse restaurants based on preferences such as cuisine, price range, dietary restrictions, and ratings, while viewing detailed information including menu items, location, operating hours, and reviews. Users can also rate restaurants, leave feedback, and upload photos of their meals to help others make informed dining decisions. Users can share recommendations with friends too.
## Restaurant
In our program, Restaurants are partner stakeholders who use the platform to represent their brand, reach nearby students and campus community members, and actively manage their public presence. Restaurant owners or managers can register and log in to a dedicated business account, create and maintain a detailed restaurant profile with information such as description, cuisine type, price range, photos, location, and operating hours, and update this information as their menu or services evolve. They can respond directly to user reviews and feedback to address concerns, highlight improvements, and build trust with potential customers, while also using the platform’s messaging features to communicate with users for clarifications, special requests, or promotions. Restaurants can view the composite neighborhood score and related analytics to understand how they rank within their area, compare nearby neighborhoods, and identify opportunities to improve appeal (for example, hygiene, affordability, or cuisine diversity). Through these capabilities, Restaurants use the platform not only as a discovery channel, but as a management and engagement tool to maintain accurate information, foster relationships with diners, and stay competitive within their local dining ecosystem.
## Administrator
In our program, Admins are system managers responsible for maintaining platform integrity, accuracy, and performance. Admins authenticate users and restaurants to ensure secure access and prevent fraudulent activity. They oversee user and restaurant management, including moderating accounts and handling reports. Admins manage the data pipeline by integrating external datasets (such as NYC Open Data), monitoring system data flow, and ensuring data consistency across the platform. They recompute composite scores to maintain fair and unbiased restaurant rankings. Through these responsibilities, Admins ensure the platform remains trustworthy, transparent, and operational for all users and restaurant partners.

# Epics
## Communicate with each other – Restaurant & User
Restaurants can communicate directly with users to answer questions, handle special requests, and share important updates. This communication channel may include messaging or chat features that support one‑to‑one conversations, enabling restaurants to personalize service for students and community members. By staying responsive, restaurants can strengthen relationships with diners and encourage repeat visits. A business account allows restaurants to engage with customer feedback and manage their reputation on the platform. Restaurants can read individual reviews and overall ratings, understand recurring issues or compliments, and respond publicly to show that they are listening and improving. This two‑way interaction helps build trust and encourages more constructive feedback from diners. Users can communicate with restaurants and friends to enhance their dining experience.
* As a restaurant, I want to send and receive messages from users so that I can answer questions about menu items, reservations, or dietary needs.
* As a restaurant, I want to control my communication settings (e.g., enable/disable messages, set office hours for replies) so that expectations around response times are clear.
* As a restaurant, I want to receive notifications when I get a new message so that I can respond promptly.
* As a restaurant, I want to see all reviews and ratings left by users so that I can understand customer satisfaction and pain points.
* As a restaurant, I want to respond publicly to user reviews so that I can clarify issues, thank customers, and demonstrate good customer service.
* As a restaurant, I want to view a history of my responses so I can track how I have addressed user feedback over time.
* As a user, I want to chat with restaurants so I can ask questions or get more information.
* As a user, I want to chat with friends so we can plan dining together.

## Maintain the Platform – Administrator

Admins are responsible for ensuring the security, integrity, reliability, and fairness of the entire platform. They oversee secure authentication and access control to prevent unauthorized activity, manage the lifecycle and conduct of user and restaurant accounts, supervise the platform’s data infrastructure and external integrations, govern the composite scoring system to ensure unbiased evaluations, and monitor overall system performance to maintain operational stability.

Through centralized oversight of security, moderation, data accuracy, scoring transparency, and system health, Admins safeguard user trust, protect restaurant credibility, and ensure the platform remains accurate, compliant, and fully functional.

- As an Admin, I want to verify and control account access (including approving business accounts and enforcing security policies) so that unauthorized or fraudulent use is prevented.
- As an Admin, I want to monitor authentication logs and suspicious activity so that potential security threats are detected and addressed early.
- As an Admin, I want to review reported content, moderate accounts, and correct inaccurate information so that community standards and data integrity are maintained.
- As an Admin, I want to remove fraudulent reviews or spam and review account histories so that moderation decisions are fair and evidence-based.
- As an Admin, I want to oversee data ingestion processes, including external datasets, so that system information remains current and consistent.
- As an Admin, I want to detect and resolve data inconsistencies and audit data updates so that recommendations and rankings remain accurate.
- As an Admin, I want to recompute composite scores and validate scoring logic so that restaurant evaluations remain transparent and unbiased.
- As an Admin, I want to maintain historical scoring records and investigate anomalies so that trends can be audited and manipulation is prevented.
- As an Admin, I want to monitor system performance and receive alerts for technical failures so that downtime and service disruptions are minimized.
- As an Admin, I want to review system-wide audit logs so that platform operations remain transparent and accountable.