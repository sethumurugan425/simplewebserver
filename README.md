
# EX01 Developing a Simple Webserver
## Date:09.12.2026

## AIM:
To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

## DESIGN STEPS:
### Step 1: 
HTML content creation.

### Step 2:
Design of webserver workflow.

### Step 3:
Implementation using Python code.

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.

### Step 6:
Start an HTTP server on a specific port.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:
~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Device Specifications</title>
</head>
<body>
    <h2 style="text-align: center;">DEVICE SPECIFICATIONS - 25016526</h2>

    <table border="1" cellspacing="2" cellpadding="20">
        <tr>
            <th>S.No</th>
            <th>Device specification</th>
            <th>Description</th>
        </tr>
        <tr>
            <td>1</td>
            <td>Storage</td>
            <td>954 GB</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Graphics card</td>
            <td>128 GB</td>
        </tr>
        <tr>
            <td>3</td>
            <td>Installed RAM</td>
            <td>16 GB</td>
        </tr>
        <tr>
            <td>4</td>
            <td>Processor</td>
            <td>Intel(R) Core(TM) Ultra 5 125H</td>
        </tr>
        <tr>
            <td>5</td>
            <td>Product ID</td>
            <td>00342-42784-66091-AAOEM</td>
        </tr>
    </table>
</body>
</html>
~~~
## OUTPUT:
<img width="1293" height="551" alt="Screenshot 2026-12-09 182544" src="https://github.com/user-attachments/assets/5cff0b10-e120-46c3-96b4-8cece6216509" />
<img width="1320" height="868" alt="Screenshot 2026-12-09 182617" src="https://github.com/user-attachments/assets/23e6f931-5907-42c0-b3bb-00a461704625" />
<img width="1462" height="558" alt="Screenshot 2026-12-09 183026" src="https://github.com/user-attachments/assets/47654022-5e31-4696-832b-b28528fcffd0" />


## RESULT:
The program for implementing simple webserver is executed successfully.
