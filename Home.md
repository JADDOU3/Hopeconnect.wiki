HopeConnect System 

1. Technologies Used
Backend
Framework: Node.js with Express.js


Database: MySQL with Sequelize ORM


Authentication: JWT (JSON Web Tokens) with bcrypt for password hashing


Security:


Helmet for HTTP security headers


Express Rate Limit for rate limiting


Documentation:


Swagger/OpenAPI for API documentation


JSDoc for code documentation


Docsify for project documentation


Email: Nodemailer for email functionality


File Handling: Multer for file uploads


Other Libraries:


CORS for cross-origin resource sharing


dotenv for environment variables


YAML for configuration


Development Tools
Version Control: Git


Package Management: npm


Development Server: Nodemon for auto-restarting during development


Documentation Generation: JSDoc with Docdash template



2. Architecture, Details, and Justification
Layered Architecture
HopeConnect follows a layered architecture pattern to separate concerns and improve maintainability and testability:
Routes Layer


Defines API endpoints and handles HTTP requests/responses


Responsible for routing, parameter extraction, and response formatting


Organized by resource type (orphanage, orphan, user, etc.)


Services Layer


Contains business logic


Implements business rules and workflows


Handles transactions and complex operations


Coordinates between different models


Models Layer


Represents data structures and database interactions


Uses Sequelize ORM for database operations


Defines data schemas and relationships


Handles data validation


Data Storage


MySQL relational database for structured data storage


Design Patterns
MVC Pattern (Modified):


Models: Sequelize models represent data structure


Controllers: Split between routes and services


Views: Not applicable (pure API application)


Repository Pattern:


Sequelize models act as repositories for database operations


Middleware Pattern:


Express middleware handles cross-cutting concerns:


Authentication and authorization


Error handling


Request logging
Security Architecture
Authentication: JWT-based


Users authenticate with credentials and receive a JWT


JWT included in subsequent requests


Middleware validates JWT and extracts user information


Authorization: Role-based access control


User roles: admin, donor, volunteer


Middleware enforces role-based access


Data Protection:


Password hashing with bcrypt


HTTPS support


Security headers via Helmet


Rate limiting to prevent abuse


Justification
Layered Architecture: Separation of concerns improves maintainability and testability


ORM Usage: Sequelize ORM provides type safety, migration support, abstracts DB operations


JWT Authentication: Stateless, scalable, microservices friendly


Role-Based Access: Ensures proper access control


Transaction Support: Maintains data consistency across multiple table modifications

3. Database Schema in Detail
HopeConnect uses MySQL with Sequelize ORM. The main models include:
User Model
Represents users (donors, volunteers, admins)


Fields:


id (PK)


name


email (unique)


password (hashed)


role (enum: admin, donor, volunteer)


phone


address


profileImage


timestamps


Orphanage Model
Represents registered orphanages


Fields:


id (PK)


name


address


contactPerson


phone


email


description


isVerified (boolean)


rating (float)


timestamps


Orphan Model
Represents children in orphanages


Fields:


id (PK)


name


age


gender (enum: male, female)


educationStatus


healthCondition


background


orphanageId (FK)


profileImage


isAvailableForSponsorship (boolean)


timestamps


Sponsorship Model
Represents sponsorship relationships between donors and orphans


Fields:


id (PK)


sponsorId (FK to User)


orphanId (FK)


startDate


endDate


amount (decimal)


frequency (enum: monthly, quarterly, yearly, one-time)


status (enum: active, paused, ended)


notes


timestamps


Donation Model
Represents donations made by users to orphanages


Fields:


id (PK)


amount (decimal)


category (enum: general-funds, education, medical, emergency)


donationType (enum: money, clothes, food, educational, other)


description


status (enum: pending, completed, failed)


donorId (FK to User)


orphanageId (FK)


sponsorshipId (FK, optional)


transactionId


campaignId (FK, optional)


createdBy (FK to User)


transactionFee (decimal)


netAmount (decimal)


timestamps


DonationsTracking Model
Tracks donation status and updates


Fields:


id (PK)


donationId (FK)


status (enum: pending, received, processing, shipped, completed, thanked)


title


description


imageUrl


isRead (boolean)


createdBy (FK to User)


timestamps


DeliveryTracking Model
Tracks physical donation deliveries


Fields:


id (PK)


donationId (FK)


status (enum: PENDING, ASSIGNED, PICKUP_IN_PROGRESS, PICKED_UP, IN_TRANSIT, DELIVERED, CANCELLED)


pickupAddress


deliveryAddress


pickupDate


deliveryDate


currentLocation


timestamps


Volunteer Model
Represents volunteer profiles


Fields:


id (PK)


userId (FK to User)


servicesOffered (JSON)


availability


preferredLocation


skills


experience


timestamps


OrphanageHelpRequest Model
Represents help requests from orphanages


Fields:


id (PK)


title


description


requestType (enum: medical, educational, maintenance, supplies, other)


urgencyLevel (enum: low, medium, high, critical)


requiredSkills


startDate


endDate


status (enum: open, in_progress, completed, cancelled)


orphanageId (FK)


timestamps


Review Model
Represents user reviews of orphanages


Fields:


id (PK)


userId (FK)


orphanageId (FK)


rating (integer 1-5)


comment


timestamps


Campaign Model
Represents fundraising campaigns


Fields:


id (PK)


title


description


goalAmount (decimal)


currentAmount (decimal)


isEmergency (boolean)


timestamps


Partnership Model
Represents partner organizations


Fields:


id (PK)


name


type (enum: NGO, charity, humanitarian)


contactEmail


phone


address


description


timestamps


OrphanagePartnership Model (Junction Table)
Represents relationships between orphanages and partners


Fields:


id (PK)


orphanageId (FK)


partnerId (FK)


partnershipStatus (enum: active, pending, inactive)


timestamps



Relationships
User has many Donations, Sponsorships, and Reviews


Orphanage has many Orphans, OrphanageHelpRequests, and Reviews


Orphan belongs to Orphanage and has many Sponsorships


Donation belongs to User, Orphanage, and optionally Sponsorship and Campaign


Volunteer belongs to User and has many VolunteerHelpRequests


Campaign has many Donations


Partnership has many OrphanagePartnerships


Orphanage has many OrphanagePartnerships

4. URI Structure
The API follows a RESTful structure with the base path /api/v1/:
User Management
GET /api/v1/user — List users


GET /api/v1/user/:id — Get user by ID


POST /api/v1/user/register — Register a new user


POST /api/v1/user/login — Login and get authentication token


GET /api/v1/user/me — Get current user profile


Orphanage Management
GET /api/v1/orphanage — List orphanages


GET /api/v1/orphanage/:id — Get orphanage by ID


POST /api/v1/orphanage — Create a new orphanage


PUT /api/v1/orphanage/:id — Update an orphanage


DELETE /api/v1/orphanage/:id — Delete an orphanage


GET /api/v1/orphanage/statistics — Get orphanage statistics


GET /api/v1/orphanage/help-requests — List help requests from orphanages


GET /api/v1/orphanage/:id/help-requests — Get help requests for a specific orphanage


POST /api/v1/orphanage/:id/help-requests — Create a help request for an orphanage


GET /api/v1/orphanage/:id/help-requests/:requestId — Get a specific help request


PUT /api/v1/orphanage/:id/help-requests/:requestId — Update a help request


DELETE /api/v1/orphanage/:id/help-requests/:requestId — Delete a help request


Orphan Management
GET /api/v1/orphan — List orphans


GET /api/v1/orphan/:id — Get orphan by ID


POST /api/v1/orphan — Create a new orphan profile


PUT /api/v1/orphan/:id — Update an orphan profile


DELETE /api/v1/orphan/:id — Delete an orphan


GET /api/v1/orphan/sponsorships — List orphans available for sponsorship


Sponsorship Management
GET /api/v1/sponsorship — List sponsorships


GET /api/v1/sponsorship/:id — Get sponsorship by ID


POST /api/v1/sponsorship — Create a new sponsorship


PUT /api/v1/sponsorship/:id — Update a sponsorship


DELETE /api/v1/sponsorship/:id — Delete a sponsorship


Donation Management
GET /api/v1/donation — List donations


GET /api/v1/donation/:id — Get donation by ID


POST /api/v1/donation — Create a new donation


PUT /api/v1/donation/:id — Update a donation


DELETE /api/v1/donation/:id — Delete a donation


GET /api/v1/donation/updates — Get all donation updates


GET /api/v1/donation/:id/updates — Get updates for a specific donation


GET /api/v1/donation/:id/updates/:updateId — Get a specific update for a donation


Volunteer Management
GET /api/v1/volunteer — List volunteers


GET /api/v1/volunteer/:id — Get volunteer by ID


PUT /api/v1/volunteer/:id — Update a volunteer profile


DELETE /api/v1/volunteer/:id — Delete a volunteer profile


GET /api/v1/volunteer/search — Search for volunteers


PUT /api/v1/volunteer/:id/verify — Verify a volunteer


POST /api/v1/volunteer/:id/apply — Apply to a help request


DELETE /api/v1/volunteer/:id/applications/:applicationId — Cancel an application


GET /api/v1/volunteer/:id/matches — Match volunteer to opportunities


Review Management
GET /api/v1/review — List reviews


GET /api/v1/review/:id — Get review by ID


POST /api/v1/review — Create a new review


PUT /api/v1/review — Update a review


DELETE /api/v1/review — Delete a review


Delivery Tracking
GET /api/v1/deliveryTracking — List delivery tracking records


GET /api/v1/deliveryTracking/:id — Get delivery tracking by ID


POST /api/v1/deliveryTracking — Create a new delivery tracking record


PUT /api/v1/deliveryTracking/:id — Update a delivery tracking record


DELETE /api/v1/deliveryTracking/:id — Delete a delivery tracking record


GET /api/v1/deliveryTracking/:id/location — Get current location of a delivery


Partnership Management
GET /api/v1/partnership — List partnerships


GET /api/v1/partnership/:id — Get partnership by ID


POST /api/v1/partnership — Create a new partnership


PUT /api/v1/partnership/:id — Update a partnership


DELETE /api/v1/partnership/:id — Delete a partnership



5. Wiki Description
API Documentation
Tool: Swagger/OpenAPI


Access: /api-docs/ endpoint


Content:


Detailed API endpoint documentation


Request/response schemas


Authentication requirements


Example requests and responses


Code Documentation
Tool: JSDoc with Docdash template


Access: Generated HTML docs in docs/code/ directory


Content:


Detailed API reference for developers


Function documentation


Parameter descriptions


Return value documentation


Type information


Project Documentation
Tool: Docsify


Access: Served at port 3030 via npm run docs:serve


Content:


Getting Started Guide


System Architecture


Database Models


Routes and Controllers


Services


Middleware


Utilities


Configuration


Development Guide


Deployment Instructions


Documentation Structure
docs/code/ — JSDoc-generated code documentation


docs/project/ — Docsify project documentation


README.md — Overview


getting-started.md — Installation and setup


architecture.md — System architecture


api-documentation.md — API endpoints


models.md — Database models


routes.md — API routes


services.md — Business logic


middleware.md — Express middleware


configuration.md — Configuration options


development-guide.md — Guidelines for developers



6. System Features Implementation
1. Orphan Profiles & Sponsorships
Orphan Profiles:


Detailed profiles with personal info (name, age, gender)


Health and education status tracking


Background information


Profile images


Availability for sponsorship status


Sponsorship Management:


One-to-many relationship between sponsors and orphans


Sponsorship frequencies: monthly, quarterly, yearly, one-time


Sponsorship status tracking (active, paused, ended)


Start and end date tracking


Automatic updates to orphan availability status


Sponsorship-linked donations


Implementation Details:


Setting isAvailableForSponsorship to false when sponsored


Reverting availability when sponsorship ends


Filtering by status, frequency, and date range


Filtering orphans by availability



2. Donation Management System
Donation Types:


Monetary donations


Physical donations (clothes, food, educational materials)


Sponsorship-linked donations


Campaign-linked donations


Donation Categories:


General funds


Education


Medical


Emergency


Donation Tracking:


Status updates: pending, received, processing, shipped, completed, thanked


Detailed tracking with titles, descriptions, images


Read/unread status for updates


Transaction fees and net amount calculation


Physical Donation Delivery Tracking:


Delivery statuses: pending, assigned, pickup in progress, picked up, in transit, delivered, cancelled


Pickup and delivery address management


Current location tracking


Scheduled pickup and delivery dates


Implementation Details:


Transactions for data consistency


Email notifications for confirmations


Special handling for emergency donations


Transparent fee calculation and reporting


3. Volunteer & Service Matching
Volunteer Profiles:


Services offered (stored as JSON)


Availability scheduling


Preferred locations


Skills and experience tracking


Help Requests:


Detailed info: title, description


Categorization: medical, educational, maintenance, supplies, other


Urgency levels: low, medium, high, critical


Required skills specification


Status tracking: open, in progress, completed, cancelled


Matching System:


Matches based on skills, location preferences, availability


Volunteers can apply to help requests


Application acceptance or rejection


Implementation Details:


Skills stored in structured format for efficient matching


Matching algorithm considers location, skills, availability


Volunteer and admin search features


Application status tracking throughout lifecycle


4. Trust & Transparency
Orphanage Verification:


Verification status for orphanages


Only verified orphanages receive donations and volunteers


Admin-managed verification process


Review System:


User reviews with ratings (1-5 stars) and comments


Average ratings on orphanage profiles


Reviews help donors decide


Donation Tracking:


Detailed tracking of donation use


Status updates with optional images


Donors see exact usage of funds


Physical donation delivery tracking


Financial Transparency:


Transaction fees calculated and displayed


Net amounts tracked


Donation statistics for administrators


Implementation Details:


Reviews linked to verified users to prevent fake reviews


Timestamped donation tracking updates


Automated orphanage rating calculation


Comprehensive audit trails for transactions


5. Emergency Support System
Emergency Campaigns:


Campaigns marked as emergency


Priority in UI


Special notifications for emergency donations


Urgent Help Requests:


Critical urgency marking


Prioritized volunteer matching


Expedited processing


Rapid Response:


Immediate email notifications for emergency donations


Priority delivery tracking


Special handling for medical and critical needs


Implementation Details:


isEmergency flag triggers special handling


Emergency donations earmarked for urgent needs


Priority matching for critical requests


6. Logistics & Resource Distribution
Physical Donation Tracking:


Full lifecycle tracking from donor to recipient


Status updates at each delivery stage


Location tracking


Delivery Management:


Pickup and delivery address management


Scheduling pickup and delivery


Current location updates


Status notifications


Resource Allocation:


Donations allocated to specific needs


Campaigns target resource gaps


Help requests specify required resources


Implementation Details:


DeliveryTracking model manages delivery process


Real-time delivery status updates


Support for various physical donation types


7. Revenue Model & Sustainability
Transaction Fees:


Optional fees on donations


Transparent fee calculation


Fees cover operational costs


Sponsorship Model:


Recurring sponsorships provide predictable revenue


Multiple frequency options


Automatic renewals and payment processing


Campaign Fundraising:


Goal-based campaigns


Progress tracking


Special campaigns for specific needs


Partnerships:


Management of external organization partnerships


Different partnership types (NGO, charity, humanitarian)


Status tracking (active, pending, inactive)


Implementation Details:


Fee calculated as percentage of donation


Tracks gross and net amounts


Sponsorships designed for long-term sustainability


Campaigns address specific funding needs


Partnerships extend platform reach and impact



Summary
HopeConnect is a comprehensive platform connecting donors, volunteers, and orphanages. Built with robust architecture and modern technologies, it emphasizes security, scalability, and maintainability.
Key system strengths:
Comprehensive orphan profiles & flexible sponsorship management


Transparent donation tracking and impact reporting


Effective volunteer matching to orphanage needs


Trust-building through verification, reviews, and transparent tracking


Emergency response features for urgent needs


Efficient logistics tracking physical donations end-to-end


Sustainable revenue model with fees, sponsorships, and partnerships


The platform is designed to be scalable, secure, and user-friendly, benefiting all stakeholders in the orphan care ecosystem.




