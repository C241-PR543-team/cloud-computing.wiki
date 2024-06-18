# Welcome to the cloud-computing wiki!
This is a wiki page of [Moove](https://github.com/C241-PR543-team)'s back-end RESTful API.
# Table of Contents
- [Home](https://github.com/C241-PR543-team/cloud-computing/wiki)
	- [Authentication](#authentication)
	- [Base URL](#base-url)
	- [Endpoints](#endpoints)
- [Authentication](https://github.com/C241-PR543-team/cloud-computing/wiki/Authentication)
- [Plan](https://github.com/C241-PR543-team/cloud-computing/wiki/Plan)
- [Location & Place](https://github.com/C241-PR543-team/cloud-computing/wiki/Location-&-Place)
- [User](https://github.com/C241-PR543-team/cloud-computing/wiki/User)
# API Documentation
The following is Moove API documentation. Below you'll find all the necessary information to integrate and use our API effectively.
## Base URL

```
Ask
```
## Endpoints
This is a quick recap of Moove API endpoints, you can access the details on the related wiki pages.

For every endpoint that require authorization, please provide the JWT token on header `authorization`. 

| Endpoint                       | HTTP Method | Description                               | Auth | Available |
| ------------------------------ | ----------- | ----------------------------------------- | ---- | --------- |
| /login                         | POST        | Log in an user                            | NO   | YES       |
| /register                      | POST        | Register a new user                       | NO   | YES       |
| /logout                        | POST        | Log out an user                           | YES  | YES       |
| /plans/:plan_id                | GET         | Get plan details                          | YES  | NO        |
| /plans/                        | POST        | Create a new plan                         | YES  | NO        |
| /plans/:plan_id                | PUT         | Edit a plan                               | YES  | NO        |
| /locations                     | GET         | Get all locations/city                    | YES  | YES       |
| /locations/:location_id        | GET         | Get a location/city                       | YES  | YES       |
| /locations/:location_id/places | GET         | Get places/destination in a location/city | YES  | YES       |
| /places/:place_id              | GET         | Get a place/destination                   | YES  | YES       |
| /users/user_id                 | GET         | Get user details                          | YES  | YES       |
| /users/user_id/history         | GET         | Get user trip history                     | YES  | NO        |
| /users/user_id/plan            | GET         | Get user saved plans                      | YES  | NO        |
| /users/user_id/interest        | GET         | Get user interests                        | YES  | NO        |
| /users/:user_id                | PUT         | Edit user info                            | YES  | YES       |
| /users/:user_id/password       | PUT         | Reset user password                       | YES  | YES       |