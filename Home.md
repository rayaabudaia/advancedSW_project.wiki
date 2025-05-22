# Introduction:
HopeConnect is a backend API designed to facilitate donations, sponsorships, and support 
services for orphaned children in Gaza after the war. The platform will connect donors, sponsors, 
and volunteers with orphanages and children in need. The system will ensure transparency, 
security, and efficiency in managing resources, ensuring that donations reach the intended 
recipients.
The platform contains five primary user roles:

1. Donors: user who can contribute financial or physical donations.
2. Sponsors : build lasting relationships with orphaned children and sponsor the orphan .
3. Orphanage managers :responsible for managing specific orphanage like (make report, accept volunteer request, etc..) .
4. volunteer : volunteers in specific orphanage on specific field.
5. Admin: manages orphans profile, manages donation process, announces donation emergency, etc..

# Core Features:

1. Orphan Profiles & Sponsorships: 
• Each orphan will have a profile containing their basic details (age, name, education 
status, health condition).
• Users can sponsor an orphan through different donation models. 
• Real-time updates on the child's well-being (photos, progress reports, medical updates).

2. Donation Management System
• Users can donate money, clothes, food, and educational materials, etc.
• Different donation categories:
a. General Fund: Supports orphanages and daily needs.
b. Education Support: Funds tuition, books, and school fees.
c. Medical Aid: Covers healthcare costs for children.
d. Payment integration for seamless donations.
• Donation tracking: Users receive updates on how their contributions are used.

3. Volunteer & Service Matching
• Volunteers can register to offer services like teaching, mentoring, or healthcare 
assistance.
• Orphanages can post requests for specific help (e.g., medical visits, educational 
workshops).
• A matching system connects volunteers with relevant opportunities.

4. Trust & Transparency
• Donor dashboard: See how funds are used and receive impact reports.
• Verified orphanages and NGOs to prevent fraud.
• Reviews & ratings: Donors can leave feedback about organizations they support.

5. Emergency Support System
• Users can contribute to urgent relief campaigns (e.g., food shortage, medical crises).
• Email notifications to inform donors about critical situations.

6. Logistics & Resource Distribution
• Mapping system for real-time tracking of deliveries and donations, the donor can track the physical donation using map .
• Pickup & delivery coordination for physical donations (clothes, food).

7. Revenue Model & Sustainability
• Small transaction fees on donations to cover operational costs.
• Partnerships with NGOs, charities, and humanitarian organizations.

# Additional Feature:
To ensure trust between donors and orphanage, an external payment API integrates PayPal for processing financial donations.

# Technologies Used:
* Node.js + Express: for Backend, we use it because Node.js enables the development of fast and scalable backend applications using JavaScript. Its non-blocking, event-driven architecture makes it well-suited for handling multiple concurrent requests efficiently. Express is flexible, giving full control over middleware, routing, etc...

* MySQL: Database.

* Sequelize: is a promise-based Node.js Object-Relational Mapping that simplifies database management by handling models, associations, and CRUD(creat,read,update,delete)operations while reducing the need for repetitive SQL code.

* Postman:  API Testing and Documentation Tool

* Git: Version control system.

# The used Architecture: Model, Controller, Route 
 Why This Architecture? 
* Scalability : Each part (Model, Controller, Routes) is independent, making it easy to scale.
* Maintainability : Code is organized, making debugging and updates easier.
* Security : Prevents direct access to the database, reducing risks.
* Flexibility : Can integrate with React, Angular, Mobile apps as a REST API

# The database UML:
![WhatsApp Image 2025-05-18 at 23 01 05_3d5b51c6](https://github.com/user-attachments/assets/cae072f7-1cd5-4437-888e-37577021574c)





# API Documentation
The API documentation using Postman. [[click here](https://documenter.getpostman.com/view/44624396/2sB2qXjhgG)].

# Demo
The demo video [[click here](https://drive.google.com/file/d/1ZLA3GvKCsGUnJXP2IkLznogiTvVpxy2o/view?usp=sharing)].
