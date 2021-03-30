# Database Schema

## Users

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| fullName | String(50) | Not Null, 30 chars or less |
| email | String (50) | Not Null, Unique, 50 chars or less |
| Host | Boolean | Default: False, Nullable |
| hashedPassword | string.binary | Not Null |
| profileImage | text | Nullable |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Unique index on `[email]`
* Migration `hasMany` `Bookings` association
* Migration `hasMany` `Reservations` association
* Migration `hasMany` `Comments` association
* Migration `hasMany` `Reviews` association

***

## Bookings

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| Title | String (250) | Not Null |
| userId | Integer | Foreign Key, Not Null |
| Price | Numeric | Not Null |
| Description | Text | Not Null |
| stateId | Integer | Foreign Key, Not Null|
| Address | Text | Not Null|
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Migration `belongsTo` `States` association
* Migration `belongsTo` `Users` association
* Migration `hasMany` `Reservations` association
* Migration `belongsToMany` `Amenities` association

## Pictures

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| bookingId | integer | Foreign Key, Not Null |
| photoUrl | TEXT | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Migration `belongsTo` `Bookings` association


## Reservations

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | foreign key, not null|
| bookingId | integer | foreign Key, not null|
| startDate | Date | Not Null |
| endDate | Date | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Migration `belongsTo` `Booking` association
* Migration `belongsTo` `User` association


## Reviews

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | Foreign Key, Not Null |
| bookingId | integer | Foreign Key, Nullable |
| numberOfStars | INTEGER | Not Null| 
| content | text | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Migration `belongsTo` `Users` association
* Migration `belongsTo` `Bookings` association


## Comments

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | Foreign Key, Not Null |
| reviewId | integer | Foreign Key, Not Null |
| content | text | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Migration `belongsTo` `Booking` association
* Migration `belongsTo` `Users` association


## States

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| stateName | String | Not Null |
| capital | String | Not Null  |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

## Amenities

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| Amenity | String | Not Null |

### Model Associations:
* Migration `belongsToMany` `Booking` association

## Amenities

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| Amenity | String | Not Null |

## BookingsAmenitiesJoinTable

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| bookingId | integer | foreign Key, Not Null |
| amenityId | integer | foreign Key, Not Null |

***
## Visual Aid
[![Bp-n-G-6.png](https://i.postimg.cc/J7b587R0/Bp-n-G-6.png)](https://postimg.cc/CdxqHgBp)
***

