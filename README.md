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
    <title>Timetable</title>
</head>

<body>
    <center>
        <img src="/static/logo.png" height="150" width="800">
    </center>

    <h3 align="center"> SLOT TIME TABLE - THARUN S (26018915) </h3>

    <table align="center" border="5" cellpadding="6" cellspacing="2" bgcolor="cyan">

        <tr>
            <th bgcolor="yellow">Day</th>
            <th bgcolor="yellow">8-10</th>
            <th bgcolor="yellow">10-12</th>
            <th bgcolor="yellow">12-1</th>
            <th bgcolor="yellow">1-3</th>
            <th bgcolor="yellow">3-5</th>
        </tr>

        <tr>
            <th bgcolor="yellow">MONDAY</th>
            <td>COMPUTER ARCHITECTURE</td>
            <td>PYTHON PROGRAMMING</td>
            <td rowspan="6">L<br>U<br>N<br>C<br>H</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
        </tr>

        <tr>
            <th bgcolor="yellow">TUESDAY</th>
            <td>CYBER LAW AND COMPLIANCE</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td>FREE SLOT</td>
        </tr>

        <tr>
            <th bgcolor="yellow">WEDNESDAY</th>
            <td>CALCULUS AND MATRIX ALGEBRA</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
        </tr>

        <tr>
            <th bgcolor="yellow">THURSDAY</th>
            <td>PYTHON PROGRAMMING</td>
            <td>CYBER LAW AND COMPLIANCE</td>
            <td>GERMAN LANGUAGE A1 BASIC</td>
            <td>FREE SLOT</td>
        </tr>

        <tr>
            <th bgcolor="yellow">FRIDAY</th>
            <td>PYTHON PROGRAMMING</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
        </tr>

        <tr>
            <th bgcolor="yellow">SATURDAY</th>
            <td>CALCULUS AND MATRIX ALGEBRA</td>
            <td>COMPUTER ARCHITECTURE</td>
            <td>GERMAN LANGUAGE A1 BASIC</td>
            <td>FREE SLOT</td>
        </tr>

    </table>

    <br>

    <table border="5" cellpadding="7" cellspacing="2" align="center">

        <tr>
            <th><h4>S.NO</h4></th>
            <th><h4>SUBJECT CODE</h4></th>
            <th><h4>SUBJECT NAME</h4></th>
        </tr>

        <tr>
            <th>1.</th>
            <td>19MA201</td>
            <td>CALCULUS AND MATRIX ALGEBRA</td>
        </tr>

        <tr>
            <th>2.</th>
            <td>19GE626</td>
            <td>GERMAN LANGUAGE A1 BASIC</td>
        </tr>

        <tr>
            <th>3.</th>
            <td>19AI301</td>
            <td>PYTHON PROGRAMMING</td>
        </tr>

        <tr>
            <th>4.</th>
            <td>19AI414</td>
            <td>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
        </tr>

        <tr>
            <th>5.</th>
            <td>19CS418</td>
            <td>CYBER LAW AND COMPLIANCE</td>
        </tr>

        <tr>
            <th>6.</th>
            <td>19CS305</td>
            <td>COMPUTER ARCHITECTURE</td>
        </tr>

    </table>

</body>
</html>
```

## OUTPUT
![alt text](<Screenshot 2026-12-01 135304.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
