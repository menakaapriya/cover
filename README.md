# Ex.06 Book Front Cover Page Design
## Date:19-12-2026

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
index.html
```

<!DOCTYPE html>
<html>
<head>
    <title>Book Cover Design</title>

    <style>
        body {
            background-color: #f5f5dc;
            font-family: Georgia, serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .cover {
            width: 320px;
            height: 460px;
            background-color: #8b0000;
            color: white;
            text-align: center;
            padding: 25px;
            box-sizing: border-box;
            border: 8px double gold;
            box-shadow: 8px 8px 15px gray;
        }

        h1 {
            color: gold;
            font-size: 32px;
            margin-top: 35px;
        }

        .image {
            width: 200px;
            height: 170px;
            margin: 20px auto;
            border: 3px solid gold;
            border-radius: 8px;
            overflow: hidden;
        }

        .image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        h2 {
            font-size: 21px;
        }

        p {
            color: #ffe4b5;
            font-size: 15px;
        }

        h3 {
            color: gold;
            margin-top: 10px;
        }
    </style>
</head>

<body>

    <div class="cover">

        <h1>THE MAGIC WORLD</h1>

        <div class="image">
            <img src="https://images.unsplash.com/photo-1519682337058-a94d519337bc?w=400"
                 alt="Book Cover Image">
        </div>

        <h2>Dream Big</h2>

        <p>A Journey Towards Success</p>

        <p><h3>AUTHOR : MENAKAA</h3></p>




    </div>

</body>
</html>
```

## OUTPUT:
![alt text](image.png)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
