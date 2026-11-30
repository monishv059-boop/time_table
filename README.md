# Ex04 Time Table
# Date:
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```

<!DOCTYPE html>
<html>
<head>
    <title>Student Time Table - Monish V</title>
</head>

<body>

    <!-- Saveetha College Logo -->

    <div align="center">
        <img src="./logo.png"
             width="750"
             height="110"
             alt="Saveetha Engineering College Logo">
    </div>

    <!-- Student Heading -->

    <h1 align="center">
        <b>SLOT TIMETABLE - MONISH V (212225220066)</b>
    </h1>


    <!-- Weekly Timetable -->

    <table border="1" align="center" cellpadding="8" cellspacing="2">

        <tr bgcolor="#4B0082" style="color:white;">
            <th>Time</th>
            <th>Sunday</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <!-- 8 AM -->

        <tr bgcolor="#DCEAF7">
            <td bgcolor="#4B0082" style="color:white;">8am</td>
            <td></td>
            <td rowspan="2">Fundamentals of Artificial Intelligence</td>
            <td></td>
            <td rowspan="2">Career Development Skills</td>
            <td></td>
            <td></td>
            <td rowspan="2">Fundamentals of Web Application Development</td>
        </tr>

        <!-- 9 AM -->

        <tr bgcolor="#DCEAF7">
            <td bgcolor="#4B0082" style="color:white;">9am</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>

        <!-- 10 AM -->

        <tr bgcolor="#DCEAF7">
            <td bgcolor="#4B0082" style="color:white;">10am</td>
            <td></td>
            <td rowspan="2">Fundamentals of Web Application Development</td>
            <td rowspan="2">Fundamentals of Web Application Development</td>
            <td rowspan="2">Fundamentals of Artificial Intelligence</td>
            <td rowspan="2">Abroad Studies Entry Preparation</td>
            <td></td>
            <td rowspan="2">Fundamentals of Artificial Intelligence</td>
        </tr>

        <!-- 11 AM -->

        <tr bgcolor="#DCEAF7">
            <td bgcolor="#4B0082" style="color:white;">11am</td>
            <td></td>
            <td></td>
        </tr>

        <!-- 12 PM -->

        <tr bgcolor="#DCEAF7">
            <td bgcolor="#4B0082" style="color:white;">12pm</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>

        <!-- 1 PM -->

        <tr bgcolor="#DCEAF7">
            <td bgcolor="#4B0082" style="color:white;">1pm</td>
            <td></td>
            <td rowspan="2">Career Development Skills</td>
            <td rowspan="2">Fundamentals of Web Application Development</td>
            <td rowspan="2">Abroad Studies Entry Preparation</td>
            <td rowspan="2">Reasoning Ability</td>
            <td rowspan="2">Fundamentals of Artificial Intelligence</td>
            <td rowspan="2">Reasoning Ability</td>
        </tr>

        <!-- 2 PM -->

        <tr bgcolor="#DCEAF7">
            <td bgcolor="#4B0082" style="color:white;">2pm</td>
            <td></td>
        </tr>

        <!-- 3 PM -->

        <tr bgcolor="#DCEAF7">
            <td bgcolor="#4B0082" style="color:white;">3pm</td>
            <td></td>
            <td></td>
            <td></td>
            <td rowspan="2">Fundamentals of C Programming</td>
            <td rowspan="2">Fundamentals of C Programming</td>
            <td rowspan="2">Fundamentals of C Programming</td>
            <td rowspan="2">Fundamentals of C Programming</td>
        </tr>

        <!-- 4 PM -->

        <tr bgcolor="#DCEAF7">
            <td bgcolor="#4B0082" style="color:white;">4pm</td>
            <td></td>
            <td></td>
            <td></td>
        </tr>

    </table>

    <br><br>

    <!-- Subject Details -->

    <h2 align="center">SUBJECT DETAILS</h2>

    <table border="1" align="center" cellpadding="10" cellspacing="0">

        <tr bgcolor="#4B0082" style="color:white;">
            <th>S.No</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td>1</td>
            <td>Fundamentals of Artificial Intelligence</td>
        </tr>

        <tr>
            <td>2</td>
            <td>Fundamentals of Web Application Development</td>
        </tr>

        <tr>
            <td>3</td>
            <td>Career Development Skills</td>
        </tr>

        <tr>
            <td>4</td>
            <td>Abroad Studies Entry Preparation</td>
        </tr>

        <tr>
            <td>5</td>
            <td>Reasoning Ability</td>
        </tr>

        <tr>
            <td>6</td>
            <td>Fundamentals of C Programming</td>
        </tr>

    </table>

</body>
</html>

```
# OUTPUT:
![alt text](<web ex 4.1.png>)

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
