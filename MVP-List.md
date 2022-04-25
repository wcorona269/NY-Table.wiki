Please add CRUD specifications to all of your MVPs.
I would start with seeding Restaurant Data and Reservations MVP before attempting Search.

User Auth
I would add Splash Page to this MVP as it is mostly styling and all functionality in it will point to User Auth.
Also add error handling when it comes to user errors when attempting to sign up and sign in.
I’d specify what users can do without logging in for this MVP.
Demo/Guest Login is expected in this MVP and not considered a Bonus.
Restaurant Search
You’ve nixed the Create Restaurants, which is okay, but I think you need to elaborate more on this section.
What can Users see when it comes to Searching Restaurants and how can they interact in this MVP?
Restaurant Views & Reservations
This is a big MVP as well, so I’d like some more elaboration on what users will see here and how they can interact with this MVP.
Reviews
Will a user be able to leave a review for future reservations or only past reservations?
How much CRUD is involved in this MVP?
Bonuses
I would add more Profile functionality as a Bonus


# MVP List

myTable, an OpenTable clone, is an application which allows users to make reservations, assign ratings, and leave reviews for restaurants.

### 1. Heroku hosting (1/2 day)

### 2. User Auth (2 days)
* Users can sign up, log in/out of their accounts.
* Seed Restaurant data 
* Logged in users can use main functions (reservations, reviews, ratings).
* All users can view landing/homepage and restaurant pages

### 3. Restaurant Search (3 days)
* Users can search for restaurants in search bar
* Users can search by location, name or cuisine type

### 4. Restaurant views & Reservations (3 days)
* All users can view page for a selected restaurant
* Logged in users can make reservations from available time slots at selected restaurants
* Logged in users can also cancel reservations they have made.
* Reservations are reflected on logged-in users profile page.

### 5. Reviews (2 days)
* logged-in users can leave reviews w/ratings
* All users can view ratings and reviews

### 6. Save Restaurant (2 days)
* Logged in users have a list of "saved" restaurants on their profile page
* Logged-in users can save and un-save from their saved list

## 7. Production README (1/2 day)

# Bonus
* Users can filter reviews by date and ratings
 
### Calendar & Alerts
* Users can view their upcoming reservations and alerts/notifications in a header dropdown.