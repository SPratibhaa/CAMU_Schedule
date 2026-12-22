# Ex08 CAMU Schedule using Bootstrap
## Date: 19/10/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
<head>
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>

    <center>
        
        <p><b>SLOT TIME TABLE - JEROFIN RENNET J (26014806)</b></p>
        <table align="center" class="table">
            <tr class="bg-primary">
                <th>Day/Time</th>
                <th>8:00-9:30</th>
                <th>9:45-11:15</th>
                <th>11:30-1:00</th>
                <th>1:15-2:45</th>
                <th>3:00-4:30</th>
            </tr>
            <tr align="center">
                <th class="bg-success">MONDAY</th>
                <td>PY</td>
                <td>MAT</td>
                <td>LUNCH</td>
                <td colspan="2">FREE SLOT</td>
            </tr>
            <tr align="center">
                <th class="bg-success">TUESDAY</th>
                <td>FREE SLOT</td>
                <td>MAT</td>
                <td>LUNCH</td>
                <td>FWAD</td>
                <td>FREE SLOT</td>
            </tr>
            <tr align="center">
                <th class="bg-success">WEDNESDAY</th>
                <td>FCC</td>
                <td>FREE SLOT</td>
                <td>LUNCH</td>
                <td>FREE SLOT</td>
                <td>EDM</td>
            </tr>
            <tr align="center">
                <th class="bg-success">THURSDAY</th>
                <td>FREE SLOT</td>
                <td>MAT</td>
                <td>LUNCH</td>
                <td>CDS</td>
                <td>FREE SLOT</td>
            </tr>
            <tr align="center">
                <th class="bg-success">FRIDAY</th>
                <td colspan="2">FREE SLOT</td>
                <td>LUNCH</td>
                <td>FREE SLOT</td>
                <td>EDM</td>
            </tr>
             <tr align="center">
                <th class="bg-success">SATURDAY</th>
                <td colspan="2">FWAD</td>
                <td>LUNCH</td>
                <td>PY</td>
                <td>EDM</td>
            </tr>
        </table>

    </center>
</body>
```

## OUTPUT:
<img width="1920" height="1080" alt="Untitled Design (2)" src="https://github.com/user-attachments/assets/71bf7775-7d2d-4a0c-a4ce-937e1f5dac83" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
