
# Getting Started

this section for explain **API** Go-mongoDB:

1. Create Student
2. Get All Student
3. Get Detail Student
4. Update Student
5. Delete Student

## Create Student

this endpoint for create/insert data student.

|Command|Method|Routes|Description|
|-----------|-----------|-----------|---------------|
|Create Student|POST|`/api/student`| this endpointfor create/insert data in student

### Request Create Student

````javascript
{
    "firstname" : "pardi",
    "lastname" : "nomer 2"
}
````

### Response Create Student

````javascript
{
    "message": "Insert Success with ObjectID(\"5ddf557f127ec63fe1b05596\")"
}
````

## Get All Student

|Command|Method|Routes|Description|
|-----------|-----------|-----------|---------------|
|Get All Student|GET|`/api/student`| this endpoint for get all data Student

### Response Get All Student

````javascript
{
    "data": [
        {
            "_id": "5d283a781ce2e869fcf97d8b",
            "firstname": "example",
            "lastname": "iki lagek update "
        },
        {
            "_id": "5d331563b815a7b3485189f4",
            "firstname": "pardi",
            "lastname": "nomer 1"
        },
        {
            "_id": "5d33185d5dbd1d1f0c4f5d3a",
            "firstname": "pardi",
            "lastname": "nomer 2"
        }
    ],
    "message": "Request Success"
}
````

## Get Detail Student

|Command|Method|Routes|Description|
|-----------|-----------|-----------|---------------|
|Get Detail Student|GET|`/api/student/:ID`| this endpoint for get detail data Student

### Response Get Detail Student

````javascript

````

## Update Student

this endpoint for update data student.

|Command|Method|Routes|Description|
|-----------|-----------|-----------|---------------|
|Create Student|POST|`/api/student/:ID/update`| this endpointfor update data in student

### Request Update Student

````javascript
{
    "firstname": "example update mongoDB student",
    "lastname": "lastname example",
    "date" : "this data"
}
````

### Response Update Student

````javascript

````

## Delete Student

this endpoint for create/insert data student.

|Command|Method|Routes|Description|
|-----------|-----------|-----------|---------------|
|Create Student|POST|`/api/student/:ID/update`| this endpointfor update data in student

### Response Delete Student

````javascript

````
