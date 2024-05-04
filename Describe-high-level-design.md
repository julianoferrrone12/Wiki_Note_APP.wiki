The high-level design of the note-taking web application comprises three main components: User Interface (UI), Web Server, and Database. Let's delve into each and their logical interactions:

## 🖥️ User Interface (UI)

* This layer is responsible for providing an interface through which users can interact to create, view, and delete notes.

* UI components include:

  * Text field for entering a new note.
  * "Save" button to save the note.
  * List of saved notes, displaying either the title or a summary of the note.
  * "Delete" button beside each note to delete a specific note.

* Interactions involve:

  * User enters a new note and clicks "Save."
  * User views the list of saved notes.
  * User can click on a note to view its full content.
  * User can click the "Delete" button to remove a note.

## 🌐 Web Server

* The web server is responsible for managing requests and responses between the client (user's browser) and the database.

* It exposes a RESTful API to handle CRUD (Create, Read, Update, Delete) operations of notes.

* The server authenticates and authorizes user requests, ensuring only authorized users can access or modify their own notes.

* Interactions involve:

  * Receiving requests from the client to create, retrieve, update, or delete notes.
  * Authenticating the user to ensure they have permission for the requested operation.
  * Handling corresponding database operations (e.g., inserting a new note, fetching user's notes, deleting a note), and returning appropriate responses.

## 🗄️ Database

* The database stores all user notes, associated with their respective accounts.

* It maintains a data structure enabling efficient storage and retrieval of notes.

* The database can be relational (e.g., MySQL, PostgreSQL) or non-relational (e.g., MongoDB, Firebase Firestore), depending on scalability and complexity requirements.

* Interactions involve:

  * Storing new notes created by users.
  * Retrieving saved notes for display in the user interface.
  * Deleting notes when requested by users.
