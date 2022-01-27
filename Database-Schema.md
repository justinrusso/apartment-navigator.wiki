## MVP Schema

![](https://github.com/justinrusso/apartment-navigator/blob/main/docs/images/db-schema-mvp.jpg?raw=true)

```dbml
Table users {
  id serial [pk, increment]
  username varchar(40) [not null]
  email varchar(255) [not null]
  hashed_password varchar(255) [not null]
  first_name varchar(50) [not null]
  last_name varchar(50) [not null]
  company varchar(100)
}

Table property_categories {
  id serial [pk, increment]
  name varchar [not null]
}

Table properties {
  id serial [pk, increment]
  owner_id int [not null, ref: > users.id]
  category_id int [not null, ref: > property_categories.id]
  built_in_year smallint [not null]
  address_1 varchar [not null]
  address_2 varchar
  city varchar [not null]
  state varchar [not null]
  zip_code smallint [not null]
  created_at datetime [default: `now()`]
  updated_at datetime [default: `now()`]
}

// Studio, 1 Bedroom, (2-6) Bedrooms, 7+ Bedrooms
Table unit_categories {
  id serial [pk, increment]
  name varchar [not null]
}

Table unit_prices {
  id serial [pk, increment]
  property_id int [not null, ref: > properties.id]
  unit_category_id int [not null, ref: > unit_categories.id]
  price int [not null, note: 'Stored as whole number, convert in front end']
  sq_ft int [not null]
  created_at datetime [default: `now()`]
}

Table property_images {
  id serial [pk, increment]
  property_id int [not null, ref: > properties.id]
  unit_id int [ref: > property_units.id]
  url varchar [not null]
}

Table property_units {
  id serial [pk, increment]
  property_id int [not null, ref: > properties.id]
  unit_num varchar [not null]
  unit_category_id int [not null, ref: > unit_categories.id]
  baths smallint [not null, note: '0 - 6.5, 7+ (all should be x10 to store the whole number for halves)']
  price_id int [not null, ref: > unit_prices.id, note: 'Create a new price and change this id each time']
  sq_ft int [not null]
  floor_plan_img varchar
  created_at datetime [default: `now()`]
}

Table reviews {
  id serial [pk, increment]
  property_id int [not null, ref: > properties.id]
  user_id int [not null, ref: > users.id]
  rating smallint [not null, note: '1-5']
  comment varchar [not null]
}

Table review_summaries {
  property_id int [pk, ref: > properties.id]
  total int [not null]
  average_rating smallint [not null]
}
```

## MVP + Bonus Schema

![](https://github.com/justinrusso/apartment-navigator/blob/main/docs/images/db-schema-with-bonus.jpg?raw=true)

```dbml
Table users {
  id serial [pk, increment]
  email varchar [not null]
  password varchar [not null]
}

Table property_categories {
  id serial [pk, increment]
  name varchar [not null]
}

Table properties {
  id serial [pk, increment]
  owner_id int [not null, ref: > users.id]
  category_id int [not null, ref: > property_categories.id]
  built_in smallint [not null]
  address_1 varchar [not null]
  address_2 varchar
  city varchar [not null]
  state varchar [not null]
  zip_code smallint [not null]
  location geography(POINT,4326) [not null, note: 'lng, lat']
  created_at datetime [default: `now()`]
}

// Studio, 1 Bedroom, (2-6) Bedrooms, 7+ Bedrooms
Table unit_categories {
  id serial [pk, increment]
  name varchar [not null]
}

Table unit_prices {
  id serial [pk, increment]
  property_id int [not null, ref: > properties.id]
  unit_category_id int [not null, ref: > unit_categories.id]
  price int [not null, note: 'Stored as whole number, convert in front end']
  created_at datetime [default: `now()`]
}

Table property_images {
  id serial [pk, increment]
  property_id int [not null, ref: > properties.id]
  unit_id int [ref: > property_units.id]
  url varchar [not null]
}

Table property_units {
  id serial [pk, increment]
  property_id int [not null, ref: > properties.id]
  unit_category_id int [not null, ref: > unit_categories.id]
  baths smallint [not null, note: '0 - 6.5, 7+ (all should be x10 to store the whole number for halves)']
  price_id int [not null, ref: > unit_prices.id, note: 'Create a new price and change this id each time']
  floor_plan_img varchar
  created_at datetime [default: `now()`]
}

Table reviews {
  id serial [pk, increment]
  property_id int [not null, ref: > properties.id]
  rating smallint [not null, note: '1-5']
  comment varchar [not null]
}

Table saved_properties {
  user_id int [pk, ref: > users.id]
  property_id int [pk, ref: > properties.id]
  created_at datetime [default: `now()`]
}

Table amenities {
  id serial [pk, increment]
  name varchar [not null]
}

Table property_amenities {
  amenity_id int [pk, ref: > amenities.id]
  property_id int [pk, ref: > properties.id]
}
```