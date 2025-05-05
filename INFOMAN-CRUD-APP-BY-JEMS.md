✅ Create (POST to create.php)
* URL: http://localhost:8000/create.php
* Method: POST
* Body (raw JSON):
* {
   "e_name": "Alice",
  "e_email": "alice@example.com"
}

✅ Read (GET read.php)
* URL: http://localhost:8000/read.php
* Method: GET

✅ Update (PUT to update.php)
* URL: http://localhost:8000/update.php
* Method: PUT
* Body:
* {
  "id": "PUT_THE_OBJECT_ID_HERE",
  "e_name": "Alice Updated",
  "e_email": "alice@newmail.com"
}

✅ Delete (DELETE to delete.php)
* URL: http://localhost:8000/delete.php
* Method: DELETE
* Body:
* {
  "id": "PUT_THE_OBJECT_ID_HERE"
}