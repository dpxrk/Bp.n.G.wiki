# Database Schema

## Users

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| firstName | String(50) | Not Null, 30 chars or less |
| lastName | String(50) | Not Null, 30 chars or less |
| email | String (50) | Not Null, Unique, 50 chars or less |
| Host | Boolean | Default: False, Nullable |
| hashedPassword | string.binary | Not Null |
| profileImage | text | Nullable |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

***

## Bookings

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| Title | String (250) | Not Null |
| userId | Integer | Foreign Key, Not Null |
| Price | Numeric | Not Null |
| Description | Text | Not Null |
| Address | Text | Not Null|
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

## Pictures

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| bookingId | integer | Foreign Key, Not Null |
| photoUrl | TEXT | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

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

## Comments

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | Foreign Key, Not Null |
| reviewId | integer | Foreign Key, Not Null |
| content | text | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |


***
## Visual Aid
[![Bp-n-G.png](https://i.postimg.cc/JzdMFnTv/Bp-n-G.png)](https://postimg.cc/hXxkzSR1)
***

