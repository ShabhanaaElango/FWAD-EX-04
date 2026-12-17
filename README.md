 Ex04 Time Table
## Date:1-12-2026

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
    <title>COLLEGE TIMETABLE</title>
    
    <style>
        body {
            margin: 0;
            padding: 40px;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #d7e659, #dff935);
            text-align: center;
        }

        h1 {
            color: rgb(213, 15, 15);
            font-size: 40px;
            margin-bottom: 30px;
        }

        .container {
            background: rgba(222, 224, 225, 0.616);
            padding: 30px;
            border-radius: 15px;
            max-width: 1100px;
            margin: auto;
            box-shadow: 0 5px 20px rgba(0,0,0,0.3);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 18px;
        }

        th {
            background-color: #243b55;
            color: white;
            padding: 18px;
        }

        td {
            padding: 18px;
            border: 1px solid #ccc;
        }

        tr:nth-child(even) {
            background-color: #eaf2f8;
        }

        tr:hover {
            background-color: #d6eaf8;
        }

        .lunch {
            background-color: #ffd580;
            font-weight: bold;
        }

        h2 {
            color: #243b55;
        }
    </style>
</head>

<body>

    <h1>COLLEGE TIME TABLE</h1>

    <div class="container">

        <h2>Weekly Slot Timetable - Sri harivarshan B (26018662)</h2>

        <table>

            <tr>
                <th>Day</th>
                <th>8:00-9:30 AM</th>
                <th>9:45-11:15 AM</th>
                <th>11:30-1:00 PM</th>
                <th>1:15-2:45 PM</th>
                <th>3:00-4:30 PM</th>
            </tr>

            <tr>
                <td>Monday</td>
                <td>Fundamentals of Cryptocurrency</td>
                <td>Python Programming</td>
                <td>Mentor Meet/Lunch</td>
                <td>Free Hour</td>
                <td>Computer Architecture</td>
            </tr>

            <tr>
                <td>Tuesday</td>
                <td>Fundamentals of Web Application Development</td>
                <td>Calculus and Matrix Algebra</td>
                <td>Mentor Meet/Lunch</td>
                <td>Calculus and Matrix Algebra</td>
                <td>Free Hour</td>
            </tr>

            <tr>
                <td>Wednesday</td>
                <td>Free Hour</td>
                <td>Free Hour</td>
                <td>Mentor Meet/Lunch</td>
                <td>Free Hour</td>
                <td>Computer Architecture</td>
            </tr>

            <tr>
                <td>Thursday</td>
                <td>Python Programming</td>
                <td>Fundamentals of Cryptocurrency</td>
                <td>Mentor Meet/Lunch</td>
                <td>Fundamentals of Web Application Development</td>
                <td>Basic Electrical,Electronics and Measurement Engineering</td>
            </tr>

            <tr>
                <td>Friday</td>
                <td>Free Hour</td>
                <td>Free Hour</td>
                <td>Mentor Meet/Lunch</td>
                <td>Free Hour</td>
                <td>Fundamentals of Web Application Development</td>
            </tr>
            <tr>
                <td>Saturday</td>
                <td>Python Programming</td>
                <td>Free Hour</td>
                <td>Mentor Meet/Lunch</td>
                <td>Career Development Skills</td>
                <td>Free Hour</td>
            </tr>

        </table>

    </div>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Subjects</title>
  <style>
    table {
      border-collapse: collapse;
      font-family: "Times New Roman", serif;
      font-size: 14px;
    }
    th, td {
      border: 1px solid #999;
      padding: 6px 8px;
      text-align: left;
    }
    th { text-align: center; }
  </style>
</head>
<body>
  <table>
    <thead>
      <tr>
        <th>S. No.</th>
        <th>Subject Code</th>
        <th>Subject Name</th>
      </tr>
    </thead>
    <tbody>
      <tr><td>1.</td><td>19AI414</td><td>Fundamentals of Web Application Development (FWAD)</td></tr>
      <tr><td>2.</td><td>19AI301</td><td>Python Programming</td></tr>
      <tr><td>3.</td><td>19CS547</td><td>Fundamentals of Cryptocurrency</td></tr>
      <tr><td>4.</td><td>19EY708</td><td>Career Development Skills</td></tr>
      <tr><td>5.</td><td>19MA201</td><td>Calculus and Matrix Algebra (MAT)</td></tr>
      <tr><td>6.</td><td>19CS305</td><td>Computer Architecture</td></tr>
      <tr><td>6.</td><td>19EE305</td><td>Basic Electrical,Electronics and Measurement Engineering</td></tr>
      <tr><td>6.</td><td>ECA-SCOFT</td><td>SCOFT Mentor Meet</td></tr>
    </tbody>
  </table>
</body>
</html>
```




## OUTPUT
<img width="1819" height="865" alt="Saveetha College Weekly Timetable" src="https://github.com/user-attachments/assets/9f8263f4-f7ab-4447-8ff7-2b034eb0b0fc" />



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
