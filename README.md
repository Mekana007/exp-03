# Ex03 Time Table
## Date:1/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```

<!DOCTYPE html>
<html>
<head>
    <title>Semester Timetable</title>

    <style>
        body {
            font-family: Arial;
            background-color: #f5f5f5;
        }

        h1, h3 {
            text-align: center;
            color: darkblue;
        }

        table {
            width: 90%;
            margin: auto;
            border-collapse: collapse;
            background-color: white;
        }

        th, td {
            border: 1px solid black;
            padding: 15px;
            text-align: center;
        }

        th {
            background-color: lightblue;
        }

        .lunch {
            background-color: lightyellow;
        }
    </style>
</head>

<body>
<centre>
<img src="/static/logo.png" height="100" width="540">
</centre>

    <h1>SEMESTER TIMETABLE</h1>
    <h2>MEKANA A [26019644]</h2>
    <h3>Department of Computer Science and Engineering</h3>

    <table>
        <tr>
            <th>Day</th>
            <th>8:00 - 9:30</th>
            <th>9:45 - 11:15</th>
            <th>11:15 - 1:15</th>
            <th>1:15 - 2:45</th>
            <th>3:00 - 4:30</th>
        </tr>

        <tr>
            <th>Monday</th>
            <td>CA</td>
            <td>FWD</td>
            <td rowspan="6" class="lunch">
                <b>LUNCH<br>BREAK</b>
            </td>
            <td>Free</td>
            <td>Free</td>
        </tr>

        <tr>
            <th>Tuesday</th>
            <td>SE</td>
            <td>Free</td>
            <td>EEE</td>
            <td>Free</td>
        </tr>

        <tr>
            <th>Wednesday</th>
            <td>SE</td>
            <td>Free</td>
            <td>Free</td>
            <td>PP</td>
        </tr>

        <tr>
            <th>Thursday</th>
            <td>EDM</td>
            <td>PP</td>
            <td>Free</td>
            <td>FWD</td>
        </tr>

        <tr>
            <th>Friday</th>
            <td>EDM</td>
            <td>Free</td>
            <td>Free</td>
            <td>Free</td>
        </tr>

        <tr>
            <th>Saturday</th>
            <td>PP</td>
            <td>CA</td>
            <td>Free</td>
            <td>FWD</td>
        </tr>

        <tr>
            <th>Sunday</th>
            <td colspan="5">Holiday</td>
        </tr>
    </table>

    <h2>Subject Details</h2>

    <ul>
        <li>CA - Computer Architecture</li>
        <li>EDM - Engineering Design and Modelling</li>
        <li>SE - Software Engineering</li>
        <li>PP - Python Programming</li>
        <li>EEE - Electronic and Electrical Engineering</li>
        <li>FWD - Fundamentals of Web Application</li>
    </ul>

</body>
</html>
```

## OUTPUT
![alt text](<Screenshot 2026-12-01 225554.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
