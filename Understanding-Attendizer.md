# Code for Attendizer

Looking at the repository for Attendizer, you'll notice 2 folders: `client` and `server`.

## Client
The client is built with Next.js.

### Pages
<details>
  <summary><code>admin.js</code></summary>
  This is the admin panel. There is a table, with each row being a StudentEntry that contains the student's ID (database key), Name (full name), OSIS (9-digit student ID number), and UID (13-digit number on ID card).
  <br /><br />
  The "Edit" and "Delete" buttons allow you to edit a student's information (name, OSIS, UID), or delete the student entirely.
  <br /><br />
  To add a student, press the "Add Student" button below the table. To export the student info, press the "Export as XLSX" button.
</details>

<details>
  <summary><code>index.js</code></summary>
   This is the home page for the application. There's a small text box that takes in either a student's OSIS or UID, and a larger box above that logs recent scan-ins. If invalid information is given, an error will display. 
</details>

<details>
  <summary><code>meetings.js</code></summary>
  This is the meetings page for controlling meetings. There is a table, with each row being a MeetingEntry that contains the ID (meeting key, student key), Date (date of the meeting), and Name (full name of the student).
  <br /><br />
  The "Delete Meeting" deletes the entire meeting, which affects all scan-ins for that particular meeting. To export the meeting info, press the "Export as XLSX" button.
</details>

## Server
The server is built with Node.js, Express.js, and SQLite3.

### Models
<details>
  <summary><code>attendanceEntry.js</code></summary>
  This model is used in the many-to-many relation present in this database. The model fields are not used.
</details>

<details>
  <summary><code>database.js</code></summary>
  This file contains the connection and initialization of the database.
</details>

<details>
  <summary><code>meeting.js</code></summary>
  This model stores a meeting instance, which contains the date of the meeting.
</details>

<details>
  <summary><code>student.js</code></summary>
  This model stores a student instance, which contains the name, OSIS, and UID of the student.
</details>

### Utils
<details>
  <summary><code>interface/addStudent.js</code></summary>
  Takes in an array of students, and adds each student to the database, assuming they are correctly formatted.
</details>
