# URI Structure

The API follows a **RESTful structure** with the base path:  
`/api/v1/`

---

## User Management

- `GET /api/v1/user` — List users  
- `GET /api/v1/user/:id` — Get user by ID  
- `POST /api/v1/user/register` — Register a new user  
- `POST /api/v1/user/login` — Login and get authentication token  
- `GET /api/v1/user/me` — Get current user profile  

---

## Orphanage Management

- `GET /api/v1/orphanage` — List orphanages  
- `GET /api/v1/orphanage/:id` — Get orphanage by ID  
- `POST /api/v1/orphanage` — Create a new orphanage  
- `PUT /api/v1/orphanage/:id` — Update an orphanage  
- `DELETE /api/v1/orphanage/:id` — Delete an orphanage  
- `GET /api/v1/orphanage/statistics` — Get orphanage statistics  

### Help Requests (from Orphanages)

- `GET /api/v1/orphanage/help-requests` — List help requests  
- `GET /api/v1/orphanage/:id/help-requests` — Get help requests for specific orphanage  
- `POST /api/v1/orphanage/:id/help-requests` — Create help request for orphanage  
- `GET /api/v1/orphanage/:id/help-requests/:requestId` — Get specific help request  
- `PUT /api/v1/orphanage/:id/help-requests/:requestId` — Update a help request  
- `DELETE /api/v1/orphanage/:id/help-requests/:requestId` — Delete a help request  

---

## Orphan Management

- `GET /api/v1/orphan` — List orphans  
- `GET /api/v1/orphan/:id` — Get orphan by ID  
- `POST /api/v1/orphan` — Create a new orphan profile  
- `PUT /api/v1/orphan/:id` — Update orphan profile  
- `DELETE /api/v1/orphan/:id` — Delete an orphan  
- `GET /api/v1/orphan/sponsorships` — List orphans available for sponsorship  

---

## Sponsorship Management

- `GET /api/v1/sponsorship` — List sponsorships  
- `GET /api/v1/sponsorship/:id` — Get sponsorship by ID  
- `POST /api/v1/sponsorship` — Create a new sponsorship  
- `PUT /api/v1/sponsorship/:id` — Update a sponsorship  
- `DELETE /api/v1/sponsorship/:id` — Delete a sponsorship  

---

## Donation Management

- `GET /api/v1/donation` — List donations  
- `GET /api/v1/donation/:id` — Get donation by ID  
- `POST /api/v1/donation` — Create a new donation  
- `PUT /api/v1/donation/:id` — Update a donation  
- `DELETE /api/v1/donation/:id` — Delete a donation  

### Donation Updates

- `GET /api/v1/donation/updates` — Get all donation updates  
- `GET /api/v1/donation/:id/updates` — Get updates for specific donation  
- `GET /api/v1/donation/:id/updates/:updateId` — Get a specific update for a donation  

---

## Volunteer Management

- `GET /api/v1/volunteer` — List volunteers  
- `GET /api/v1/volunteer/:id` — Get volunteer by ID  
- `PUT /api/v1/volunteer/:id` — Update volunteer profile  
- `DELETE /api/v1/volunteer/:id` — Delete volunteer profile  
- `GET /api/v1/volunteer/search` — Search for volunteers  
- `PUT /api/v1/volunteer/:id/verify` — Verify a volunteer  
- `POST /api/v1/volunteer/:id/apply` — Apply to a help request  
- `DELETE /api/v1/volunteer/:id/applications/:applicationId` — Cancel an application  
- `GET /api/v1/volunteer/:id/matches` — Match volunteer to opportunities  

---

## Review Management

- `GET /api/v1/review` — List reviews  
- `GET /api/v1/review/:id` — Get review by ID  
- `POST /api/v1/review` — Create a new review  
- `PUT /api/v1/review` — Update a review  
- `DELETE /api/v1/review` — Delete a review  

---

## Delivery Tracking

- `GET /api/v1/deliveryTracking` — List delivery tracking records  
- `GET /api/v1/deliveryTracking/:id` — Get delivery tracking by ID  
- `POST /api/v1/deliveryTracking` — Create new delivery tracking record  
- `PUT /api/v1/deliveryTracking/:id` — Update delivery tracking record  
- `DELETE /api/v1/deliveryTracking/:id` — Delete delivery tracking record  
- `GET /api/v1/deliveryTracking/:id/location` — Get current delivery location  

---

## Partnership Management

- `GET /api/v1/partnership` — List partnerships  
- `GET /api/v1/partnership/:id` — Get partnership by ID  
- `POST /api/v1/partnership` — Create a new partnership  
- `PUT /api/v1/partnership/:id` — Update a partnership  
- `DELETE /api/v1/partnership/:id` — Delete a partnership  
