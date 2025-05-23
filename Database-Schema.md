# Database Schema in Detail

**HopeConnect** uses **MySQL** with **Sequelize ORM**. The main models include:

## User Model
Represents users (donors, volunteers, admins)

### Fields:
* **id** (PK)  
* **name**  
* **email** (unique)  
* **password** (hashed)  
* **role** (enum: admin, donor, volunteer)  
* **phone**  
* **address**  
* **profileImage**  
* **timestamps**

## Orphanage Model
Represents registered orphanages

### Fields:
* **id** (PK)  
* **name**  
* **address**  
* **contactPerson**  
* **phone**  
* **email**  
* **description**  
* **isVerified** (boolean)  
* **rating** (float)  
* **timestamps**

## Orphan Model
Represents children in orphanages

### Fields:
* **id** (PK)  
* **name**  
* **age**  
* **gender** (enum: male, female)  
* **educationStatus**  
* **healthCondition**  
* **background**  
* **orphanageId** (FK)  
* **profileImage**  
* **isAvailableForSponsorship** (boolean)  
* **timestamps**

## Sponsorship Model
Represents sponsorship relationships between donors and orphans

### Fields:
* **id** (PK)  
* **sponsorId** (FK to User)  
* **orphanId** (FK)  
* **startDate**  
* **endDate**  
* **amount** (decimal)  
* **frequency** (enum: monthly, quarterly, yearly, one-time)  
* **status** (enum: active, paused, ended)  
* **notes**  
* **timestamps**

## Donation Model
Represents donations made by users to orphanages

### Fields:
* **id** (PK)  
* **amount** (decimal)  
* **category** (enum: general-funds, education, medical, emergency)  
* **donationType** (enum: money, clothes, food, educational, other)  
* **description**  
* **status** (enum: pending, completed, failed)  
* **donorId** (FK to User)  
* **orphanageId** (FK)  
* **sponsorshipId** (FK, optional)  
* **transactionId**  
* **campaignId** (FK, optional)  
* **createdBy** (FK to User)  
* **transactionFee** (decimal)  
* **netAmount** (decimal)  
* **timestamps**

## DonationsTracking Model
Tracks donation status and updates

### Fields:
* **id** (PK)  
* **donationId** (FK)  
* **status** (enum: pending, received, processing, shipped, completed, thanked)  
* **title**  
* **description**  
* **imageUrl**  
* **isRead** (boolean)  
* **createdBy** (FK to User)  
* **timestamps**

## DeliveryTracking Model
Tracks physical donation deliveries

### Fields:
* **id** (PK)  
* **donationId** (FK)  
* **status** (enum: PENDING, ASSIGNED, PICKUP_IN_PROGRESS, PICKED_UP, IN_TRANSIT, DELIVERED, CANCELLED)  
* **pickupAddress**  
* **deliveryAddress**  
* **pickupDate**  
* **deliveryDate**  
* **currentLocation**  
* **timestamps**

## Volunteer Model
Represents volunteer profiles

### Fields:
* **id** (PK)  
* **userId** (FK to User)  
* **servicesOffered** (JSON)  
* **availability**  
* **preferredLocation**  
* **skills**  
* **experience**  
* **timestamps**

## OrphanageHelpRequest Model
Represents help requests from orphanages

### Fields:
* **id** (PK)  
* **title**  
* **description**  
* **requestType** (enum: medical, educational, maintenance, supplies, other)  
* **urgencyLevel** (enum: low, medium, high, critical)  
* **requiredSkills**  
* **startDate**  
* **endDate**  
* **status** (enum: open, in_progress, completed, cancelled)  
* **orphanageId** (FK)  
* **timestamps**

## Review Model
Represents user reviews of orphanages

### Fields:
* **id** (PK)  
* **userId** (FK)  
* **orphanageId** (FK)  
* **rating** (integer 1–5)  
* **comment**  
* **timestamps**

## Campaign Model
Represents fundraising campaigns

### Fields:
* **id** (PK)  
* **title**  
* **description**  
* **goalAmount** (decimal)  
* **currentAmount** (decimal)  
* **isEmergency** (boolean)  
* **timestamps**

## Partnership Model
Represents partner organizations

### Fields:
* **id** (PK)  
* **name**  
* **type** (enum: NGO, charity, humanitarian)  
* **contactEmail**  
* **phone**  
* **address**  
* **description**  
* **timestamps**

## OrphanagePartnership Model (Junction Table)
Represents relationships between orphanages and partners

### Fields:
* **id** (PK)  
* **orphanageId** (FK)  
* **partnerId** (FK)  
* **partnershipStatus** (enum: active, pending, inactive)  
* **timestamps**

## Relationships
1. **User** has many **Donations**, **Sponsorships**, and **Reviews**  
2. **Orphanage** has many **Orphans**, **OrphanageHelpRequests**, and **Reviews**  
3. **Orphan** belongs to **Orphanage** and has many **Sponsorships**  
4. **Donation** belongs to **User**, **Orphanage**, and optionally **Sponsorship** and **Campaign**  
5. **Volunteer** belongs to **User** and has many **VolunteerHelpRequests**  
6. **Campaign** has many **Donations**  
7. **Partnership** has many **OrphanagePartnerships**  
8. **Orphanage** has many **OrphanagePartnerships**
