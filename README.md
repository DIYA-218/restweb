# Ex.05 Complex Problem: Restaurant Website
## Date: 18-12-26

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```menu.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Menu | Vaazhai Virundhu</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<header><img src="images/banner.svg" alt="Vaazhai Virundhu, South Indian kitchen"></header>
<nav><a href="index.html">HOME</a><a href="menu.html" aria-current=page>MENU</a><a href="admin.html">ADMINISTRATION</a><a href="contact.html">CONTACT US</a></nav>
<main>
<h1>Menu</h1>
<div class=grid>
<div class=card><h3>Idli</h3><p>₹40</p></div>
<div class=card><h3>Medu Vada</h3><p>₹45</p></div>
<div class=card><h3>Masala Dosa</h3><p>₹80</p></div>
<div class=card><h3>Onion Uttapam</h3><p>₹75</p></div>
<div class=card><h3>Ven Pongal</h3><p>₹65</p></div>
<div class=card><h3>Poori Masala</h3><p>₹70</p></div>
<div class=card><h3>South Indian Meals</h3><p>₹150</p></div>
<div class=card><h3>Sambar Rice</h3><p>₹90</p></div>
<div class=card><h3>Curd Rice</h3><p>₹70</p></div>
<div class=card><h3>Vegetable Biryani</h3><p>₹140</p></div>
<div class=card><h3>Rava Kesari</h3><p>₹50</p></div>
<div class=card><h3>Filter Coffee</h3><p>₹30</p></div>
</div>
</main>
<footer>Designed and developed by DIYA </footer>
</body>
</html>
```
```index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Simple Calculator</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <main class="calculator" aria-label="Calculator">
    <h1 class="title">Calculator</h1>

    <div class="screen" aria-live="polite">
      <div id="expression" class="expression"></div>
      <div id="result" class="result">0</div>
    </div>

    <div class="keys">
      <button class="key clear" data-action="clear">C</button>
      <button class="key delete" data-action="delete">DEL</button>
      <button class="key operator" data-op="÷">÷</button>
      <button class="key operator" data-op="×">×</button>

      <button class="key" data-num="7">7</button>
      <button class="key" data-num="8">8</button>
      <button class="key" data-num="9">9</button>
      <button class="key operator" data-op="-">−</button>

      <button class="key" data-num="4">4</button>
      <button class="key" data-num="5">5</button>
      <button class="key" data-num="6">6</button>
      <button class="key operator" data-op="+">+</button>

      <button class="key" data-num="1">1</button>
      <button class="key" data-num="2">2</button>
      <button class="key" data-num="3">3</button>
      <button class="key equals" data-action="equals" rowspan="2">=</button>

      <button class="key zero" data-num="0">0</button>
      <button class="key" data-action="decimal">.</button>
    </div>
  </main>

  <script src="script.js"></script>
</body>
</html>
```
```contact.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Contact Us | Vaazhai Virundhu</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<header><img src="images/banner.svg" alt="Vaazhai Virundhu, South Indian kitchen"></header>
<nav><a href="index.html">HOME</a><a href="menu.html">MENU</a><a href="admin.html">ADMINISTRATION</a><a href="contact.html" aria-current=page>CONTACT US</a></nav>
<main>
<h1>Contact us</h1>
<address>Vaazhai Virundhu<br>12, Temple Street, Mylapore<br>Chennai 600004, Tamil Nadu</address>
<p>Phone: +91 00000 00000</p>
<p>E-mail: <a href="mailto:hello@vaazhaivirundhu.example">hello@vaazhaivirundhu.example</a></p>
</main>
<footer>Designed and developed by DIYA</footer>
</body>
</html>

```
```admin.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Administration | Vaazhai Virundhu</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<header><img src="images/banner.svg" alt="Vaazhai Virundhu, South Indian kitchen"></header>
<nav><a href="index.html">HOME</a><a href="menu.html">MENU</a><a href="admin.html" aria-current=page>ADMINISTRATION</a><a href="contact.html">CONTACT US</a></nav>
<main>
<h1>Administration</h1>
<div class=grid>
<div class=card><img src="images/person1.svg" alt="Arun Kumar"><h3>Arun Kumar</h3><p>Managing Director</p></div>
<div class=card><img src="images/person2.svg" alt="Priya Raman"><h3>Priya Raman</h3><p>General Manager</p></div>
<div class=card><img src="images/person3.svg" alt="Karthik Subramanian"><h3>Karthik Subramanian</h3><p>Head Chef</p></div>
<div class=card><img src="images/person4.svg" alt="Divya Natarajan"><h3>Divya Natarajan</h3><p>Finance Manager</p></div>
<div class=card><img src="images/person5.svg" alt="Mohammed Faizal"><h3>Mohammed Faizal</h3><p>Operations Manager</p></div>
<div class=card><img src="images/person6.svg" alt="Anitha Joseph"><h3>Anitha Joseph</h3><p>Customer Relations Officer</p></div>
</div>
</main>
<footer>Designed and developed by DIYA </footer>
</body>
</html>
```

## OUTPUT:

<img width="1485" height="818" alt="image" src="https://github.com/user-attachments/assets/a1e817ae-00f5-4ada-8661-98a344dc66e8" />

<img width="1372" height="807" alt="image" src="https://github.com/user-attachments/assets/c367c449-e4c9-494b-b4fb-f872b9386be2" />

<img width="1338" height="822" alt="image" src="https://github.com/user-attachments/assets/c27993ef-92f3-464b-bbdb-206d9be1493d" />

<img width="1307" height="816" alt="image" src="https://github.com/user-attachments/assets/bf96ba1e-e1eb-4c11-9c65-e585bd2b14fd" />

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
