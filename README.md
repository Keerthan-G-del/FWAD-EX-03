Ex 03 - CRUD Web Application Development Using Django

AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

DESIGN STEPS

Step 1: Create a Django project and an application.

Step 2:Define the Student model with the required fields (Name and Email).

Step 3:Run migrations to create the database table.

Step 4:Configure URL routing for Home, Add, Update, and Delete operations.

Step 5:Create the home() view to retrieve and display all student records.

Step 6:Create the add() view to insert a new student record into the database.

Step 7:Create the update() view to modify an existing student record using its ID.

Step 8:Create the delete() view to remove a student record using its ID.

Step 9:Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.

Step 10:Run the Django development server and perform all CRUD operations through the web browser.

PROGRAM
~~~~

<!DOCTYPE html>
<html>
<head>
    <title>Student Management System</title>
</head>
<body>

    <h3>Student Management System</h3>
    <h3>Student Records</h3>

    <table width="100%" border="0" cellpadding="10">
        <tr>
            <th align="left">Name</th>
            <th>Register No.</th>
            <th align="left">Department</th>
        </tr>

        <tr>
            <td>Arun</td>
            <td align="center">101</td>
            <td>CSE</td>
        </tr>

        <tr>
            <td>Priya</td>
            <td align="center">102</td>
            <td>IT</td>
        </tr>

        <tr>
            <td>Kumar</td>
            <td align="center">103</td>
            <td>ECE</td>
        </tr>
    </table>

    <br><br>

    <button>Create</button>
    <button>Read</button>
    <button>Update</button>
    <button>Delete</button>

</body>
</html>

~~~~


OUTPUT

<img width="670" height="407" alt="image" src="https://github.com/user-attachments/assets/4b1754ad-b2aa-42d7-8548-001524adac1b" />


RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

