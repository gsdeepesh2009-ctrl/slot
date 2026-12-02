# Ex03 Time Table
## Date:02/12/2026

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
~~~
Here’s a simple HTML slot timetable. Save it as `timetable.html` and open it in a browser. You can change the subjects and times in the table cells.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Slot Timetable</title>
  <img src="/static/logo.png" height="100" width="540">
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 30px;
      background: #f4f7fb;
      color: #222;
    }

    h1 {
      text-align: center;
      color: #2457a7;
    }

    table {
      width: 100%;
      max-width: 900px;
      margin: 20px auto;
      border-collapse: collapse;
      background: white;
      box-shadow: 0 4px 12px #00000018;
    }

    th, td {
      border: 1px solid #cbd5e1;
      padding: 14px;
      text-align: center;
    }

    th {
      background: #2457a7;
      color: white;
    }

    tr:nth-child(even) {
      background: #f1f5f9;
    }

    .break {
      background: #fff0c2;
      font-weight: bold;
    }

    @media (max-width: 600px) {
      th, td {
        padding: 8px 4px;
        font-size: 13px;
      }
    }
  </style>
</head>
<body>
  <h1>Weekly Slot Timetable</h1>

  <table>
    <thead>
      <tr>
        <th>Time Slot</th>
        <th>Monday</th>
        <th>Tuesday</th>
        <th>Wednesday</th>
        <th>Thursday</th>
        <th>Friday</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th>9:00–10:00</th>
        <td>Math</td>
        <td>English</td>
        <td>Science</td>
        <td>History</td>
        <td>Math</td>
      </tr>
      <tr>
        <th>10:00–11:00</th>
        <td>Science</td>
        <td>Math</td>
        <td>English</td>
        <td>Computer</td>
        <td>Geography</td>
      </tr>
      <tr class="break">
        <th>11:00–11:30</th>
        <td colspan="5">Break</td>
      </tr>
      <tr>
        <th>11:30–12:30</th>
        <td>English</td>
        <td>Computer</td>
        <td>Math</td>
        <td>Science</td>
        <td>Art</td>
      </tr>
      <tr>
        <th>12:30–1:30</th>
        <td>History</td>
        <td>Geography</td>
        <td>Computer</td>
        <td>Math</td>
        <td>Science</td>
      </tr>
    </tbody>
  </table>
</body>
</html>
```
~~~

## OUTPUT
![alt text](<Screenshot 2026-12-02 223017.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
