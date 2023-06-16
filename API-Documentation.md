## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }

    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```
## Journals

### Get all journals

Returns all the journals.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/journals
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Journals": [
        {
          "id": 1,
          "ownerId": 1,
          "title": "Inspiration",
          "cover": "image.url",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "entries": [
            {
                "id": 1,
                "journalId": 1,
                "title": "Day 1",
                "content": "Astronauts are cool!",
                "favorite": true,
                "mood": "happy",
                "weather": "Sunny",
                "location": "Manhattan, New York",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36",
                "tags": [{
                    "id": 1,
                    "entry_id": 1,
                    "tag_name": "space",
                    "createdAt": "2021-11-19 20:39:36",
                    "updatedAt" : "2021-11-19 20:39:36"
                    }
                ],
                "entryImages": [
                    {
                        "id": 1,
                        "entryId" : 1,
                        "imageUrl" : "image2.url",
                        "createdAt" : "2021-11-19 20:39:36",
                        "updatedAt" : "2021-11-19 20:39:36"
                    }
                ]
            },
          ]
        }
      ]
    }
    ```
### Get all Journals owned by the Current User

Returns all of the journals owned (created) by the current user

Returns all the spots owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/journals/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Journals": [
        {
          "id": 1,
          "ownerId": 1,
          "title": "Inspiration",
          "cover": "image.url",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "entries": [
            {
                "id": 1,
                "journalId": 1,
                "title": "Day 1",
                "content": "Astronauts are cool!",
                "favorite": true,
                "mood": "happy",
                "weather": "Sunny",
                "location": "Manhattan, New York",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36",
                "tags": [{
                    "id": 1,
                    "entry_id": 1,
                    "tag_name": "space",
                    "createdAt": "2021-11-19 20:39:36",
                    "updatedAt" : "2021-11-19 20:39:36"
                    }
                ],
                "entryImages": [
                    {
                        "id": 1,
                        "entryId" : 1,
                        "imageUrl" : "image2.url",
                        "createdAt" : "2021-11-19 20:39:36",
                        "updatedAt" : "2021-11-19 20:39:36"
                    }
                ]
            },
          ]
        }
      ]
    }
    ```
### Get details of a Journal from an id
 Require Authentication: false
* Request
  * Method: GET
  * URL: /api/journals/:journalId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
      ```json
        {
          "id": 1,
          "ownerId": 1,
          "title": "Inspiration",
          "cover": "image.url",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "entries": [
            {
                "id": 1,
                "journalId": 1,
                "title": "Day 1",
                "content": "Astronauts are cool!",
                "favorite": true,
                "mood": "happy",
                "weather": "Sunny",
                "location": "Manhattan, New York",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36",
                "tags": [{
                    "id": 1,
                    "entry_id": 1,
                    "tag_name": "space",
                    "createdAt": "2021-11-19 20:39:36",
                    "updatedAt" : "2021-11-19 20:39:36"
                    }
                ],
                "entryImages": [
                    {
                        "id": 1,
                        "entryId" : 1,
                        "imageUrl" : "image2.url",
                        "createdAt" : "2021-11-19 20:39:36",
                        "updatedAt" : "2021-11-19 20:39:36"
                    }
                ]
            },
          ],
          "Owner" : {
            "id": 1,
            "username" : "JohnSmith"
          }
        }
    ```
* Error response: Couldn't find a Journal with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Journal couldn't be found",
      "statusCode": 404
    }
    ```
### Create a Journal

Creates and returns a new journal.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/journals
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "title": "Inspiration",
          "cover": "image.url",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        {
          "id": 1,
          "ownerId": 1,
          "title": "Inspiration",
          "cover": "image.url",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "title": "Title must be 1-24 characters long.",
      }
    }
    ```

### Add an Entry to a Journal based on the Journal Id
Creates and returns a new entry.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/journals/:journalId/entries
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "title": "Day 1",
          "content": "Astronauts are cool!",
          "favorite": true,
          "mood": "happy",
          "weather": "Sunny",
          "location": "Manhattan, New York",
          "tags": ["space"],

    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
          "id": 1,
          "ownerId": 1,
          "title": "Inspiration",
          "cover": "image.url",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "entries": [
            {
                "id": 1,
                "journalId": 1,
                "title": "Day 1",
                "content": "Astronauts are cool!",
                "favorite": true,
                "mood": "happy",
                "weather": "Sunny",
                "location": "Manhattan, New York",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36",
                "tags": [{
                    "id": 1,
                    "entry_id": 1,
                    "tag_name": "space",
                    "createdAt": "2021-11-19 20:39:36",
                    "updatedAt" : "2021-11-19 20:39:36"
                    }
                ],
                "entryImages": [
                    {}
                ]
            }
          ]
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "title": "Title must be 1-24 characters long.",
        "content": "Content must be at least 1-15000 characters long"
      }
    }
    ```

* Error response: Couldn't find a Spot with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Journal couldn't be found",
      "statusCode": 404
    }
    ```
### Edit a Journal

Updates and returns an existing Journal.

* Require Authentication: true
* Require proper authorization: Journal must belong to the current user
* Request
  * Method: PUT
  * URL: /api/journals/:journalId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "Turkey",
      "cover": "turkey.url"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "ownerId": 1,
          "title": "Turkey",
          "cover": "turkey.url",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "entries": [
            {
                "id": 1,
                "journalId": 1,
                "title": "Day 1",
                "content": "Astronauts are cool!",
                "favorite": true,
                "mood": "happy",
                "weather": "Sunny",
                "location": "Manhattan, New York",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36",
                "tags": [{
                    "id": 1,
                    "entry_id": 1,
                    "tag_name": "space",
                    "createdAt": "2021-11-19 20:39:36",
                    "updatedAt" : "2021-11-19 20:39:36"
                    }
                ],
                "entryImages": [
                    {
                        "id": 1,
                        "entryId" : 1,
                        "imageUrl" : "image2.url",
                        "createdAt" : "2021-11-19 20:39:36",
                        "updatedAt" : "2021-11-19 20:39:36"
                    }
                ]
            },
          ],
          "Owner" : {
            "id": 1,
            "username" : "JohnSmith"
          }
        }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "title": "Title must be 1-24 characters long.",
      }
    }
    ```

* Error response: Couldn't find a Journal with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Journal couldn't be found",
      "statusCode": 404
    }
    ```
### Delete a Journal

Deletes an existing Journal.

* Require Authentication: true
* Require proper authorization: Journal must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/journals/:journalId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Journal with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Journal couldn't be found",
      "statusCode": 404
    }
    ```
## ENTRIES

### Get all Entries of the Current User

Returns all the entries written by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/entries/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Entries": [
        {
                "id": 1,
                "journalId": 1,
                "title": "Day 1",
                "content": "Astronauts are cool!",
                "favorite": true,
                "mood": "happy",
                "weather": "Sunny",
                "location": "Manhattan, New York",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36",
                "tags": [{
                    "id": 1,
                    "entry_id": 1,
                    "tag_name": "space",
                    "createdAt": "2021-11-19 20:39:36",
                    "updatedAt" : "2021-11-19 20:39:36"
                    }
                ],
                "entryImages": [
                    {
                        "id": 1,
                        "entryId" : 1,
                        "imageUrl" : "image2.url",
                        "createdAt" : "2021-11-19 20:39:36",
                        "updatedAt" : "2021-11-19 20:39:36"
                    }
                ]
            },
        {
                "id": 2,
                "journalId": 1,
                "title": "Day 2",
                "content": "I am now inspired by turkeys!",
                "favorite": true,
                "mood": "confused",
                "weather": "Cloudy",
                "location": "Manhattan, New York",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36",
                "tags": [{
                    "id": 1,
                    "entry_id": 2,
                    "tag_name": "turkey",
                    "createdAt": "2021-11-19 20:39:36",
                    "updatedAt" : "2021-11-19 20:39:36"
                    }
                ],
                "entryImages": [
                    {
                        "id": 2,
                        "entryId" : 2,
                        "imageUrl" : "turkey.url",
                        "createdAt" : "2021-11-19 20:39:36",
                        "updatedAt" : "2021-11-19 20:39:36"
                    }
                ]
            },
      ]
    }
    ```

### Get all Entries by a Journal's id

Returns all the reviews that belong to a spot specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/journals/:journalId/entries
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "ownerId": 1,
          "title": "Turkey",
          "cover": "turkey.url",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "entries": [
            {
                "id": 1,
                "journalId": 1,
                "title": "Day 1",
                "content": "Astronauts are cool!",
                "favorite": true,
                "mood": "happy",
                "weather": "Sunny",
                "location": "Manhattan, New York",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36",
                "tags": [{
                    "id": 1,
                    "entry_id": 1,
                    "tag_name": "space",
                    "createdAt": "2021-11-19 20:39:36",
                    "updatedAt" : "2021-11-19 20:39:36"
                    }
                ],
                "entryImages": [
                    {
                        "id": 1,
                        "entryId" : 1,
                        "imageUrl" : "image2.url",
                        "createdAt" : "2021-11-19 20:39:36",
                        "updatedAt" : "2021-11-19 20:39:36"
                    }
                ]
            },
          ],
        }
    ```

* Error response: Couldn't find a Journal with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Journal couldn't be found",
      "statusCode": 404
    }
    ```

### Add an Image to an Entry based on the Entry id

Create and return a new image for a entry specified by id.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: POST
  * URL: /api/entries/:entryId/images
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "image_url": "image.url3"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "image_url": "image.url3",
      "owner_id": 1,
      "createdAt" : "2021-11-19 20:39:36",
      "updatedAt" : "2021-11-19 20:39:36"
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Entry couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Cannot add any more images because there is a maximum of 4
  images per resource
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Maximum number of images for this resource was reached",
      "statusCode": 403
    }
    ```

### Edit an Entry Image

Update and return an existing entry image.

* Require Authentication: true
* Require proper authorization: Entry image must belong to the current user
* Request
  * Method: PUT
  * URL: /api/entries/:entryId/images/:imageId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "image_url": "new_image_url"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "entryId" : 1,
        "imageUrl" : "new_image_url",
        "createdAt" : "2021-11-19 20:39:36",
        "updatedAt" : "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "imageUrl": "Not a proper image",
      }
    }
    ```

* Error response: Couldn't find a Entry with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Entry couldn't be found",
      "statusCode": 404
    }
    ```

### Delete an Entry

Delete an existing entry.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/entries/:entryId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Entry with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Entry couldn't be found",
      "statusCode": 404
    }
    ```

### Delete an Entry Image

Delete an existing entry image.

* Require Authentication: true
* Require proper authorization: Entry must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/entries/:entryId/images/:imageId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Entry with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Entry couldn't be found",
      "statusCode": 404
    }
    ```


## Tags
Create and return a new tag for a entry specified by id.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: POST
  * URL: /api/entries/:entryId/tags
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "tag_name": "space"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "entry_id": 1,
      "owner_id": 1,
      "tag_name": "space",
      "createdAt" : "2021-11-19 20:39:36",
      "updatedAt" : "2021-11-19 20:39:36"
    }
    ```

* Error response: Couldn't find a Entry with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Entry couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Cannot add tag name
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Tag name must be 1-24 characters long",
      "statusCode": 403
    }
    ```
### Delete an Entry Tag

Delete an existing entry tag.

* Require Authentication: true
* Require proper authorization: Entry must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/entries/:entryId/tags/:tagId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Entry with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Entry couldn't be found",
      "statusCode": 404
    }
    ```

## Virtual Pet
Creates and returns a new virtual pet.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/virtualPet
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Joe"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "id": 1,
      "owner_id": 1,
      "name": "Joe",
      "happiness": 100
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name must be 1-15 characters long.",
      }
    }
    ```
### Edit a Virtual Pet
Update and return an existing virtual pet

* Require Authentication: true
* Require proper authorization: Virtual Pet must belong to the current user
* Request
  * Method: PUT
  * URL: /api/virtualPet/:virtualPetId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Joseph",
      "happiness": 80
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "owner_id": 1,
      "name": "Joseph",
      "happiness": 80
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name must be 1-15 characters long.",
      }
    }
    ```

* Error response: Couldn't find a Virtual Pet with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Virtual Pet couldn't be found",
      "statusCode": 404
    }
    ```
