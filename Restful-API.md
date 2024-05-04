## 📥 How does the web app get the user's notes?

* The web app can retrieve the user's notes by sending a GET request to the /items endpoint. This route is associated with the index method of the ItemController, which returns all notes belonging to the currently authenticated user.

## 💾 How does the web app save a user note?

* To save a new note, the web app sends a POST request to the /item/store endpoint. The body of the request should contain the data for the new note. This route is associated with the store method of the ItemController, responsible for creating and storing a new note in the database.

## 🔗 What are the URLs for the note resources and the verbs to expose the actions?

* The URLs for the note resources are:

  * 🛒 Get all notes: GET /items
  * 🎨 Create a new note: POST /item/store
  * 🔄 Update an existing note: PUT /item/{id}
  * 🗑️ Delete an existing note: DELETE /item/{id}

* The corresponding HTTP verbs to expose the actions are:

  * 🛒 GET for retrieving notes
  * 🎨 POST for creating a new note
  * 📤 PUT for updating an existing note
  * 🗑️ DELETE for deleting an existing note
