# Ex.07 Restaurant Website
## Name:YUVARAJ C
## Ref.no:26012582
## Date:02/12/2026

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
Publish the website in the given URL.

## PROGRAM:
```

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Royal Taste Restaurant</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #fffaf2;
    color: #292019;
}

/* NAVBAR */
header {
    background: #21150f;
    color: white;
    padding: 20px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
}

.logo {
    font-size: 27px;
    color: #e8ad50;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 12px;
    font-size: 15px;
}

nav a:hover {
    color: #e8ad50;
}

.header-btn {
    background: #e8ad50;
    color: #21150f;
    padding: 12px 20px;
    border-radius: 25px;
    text-decoration: none;
    font-weight: bold;
}

/* HERO */
#home {
    min-height: 540px;
    background:
    linear-gradient(90deg, rgba(0,0,0,.8), rgba(0,0,0,.15)),
    url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1600");

    background-size: cover;
    background-position: center;
    display: flex;
    align-items: center;
    padding: 8%;
    color: white;
}

.hero {
    max-width: 600px;
}

.hero h3 {
    color: #e8ad50;
    font-size: 28px;
    margin-bottom: 15px;
}

.hero h1 {
    font-size: 65px;
    margin-bottom: 20px;
}

.hero p {
    font-size: 19px;
    line-height: 1.7;
    margin-bottom: 30px;
}

.main-btn {
    display: inline-block;
    background: #e8ad50;
    color: #21150f;
    text-decoration: none;
    padding: 15px 28px;
    border-radius: 30px;
    font-weight: bold;
    transition: .3s;
}

.main-btn:hover {
    background: white;
    transform: translateY(-4px);
}

/* COMMON HEADING */
.section-heading {
    text-align: center;
    margin-bottom: 40px;
}

.section-heading h2 {
    font-size: 38px;
    color: #8b4b23;
    margin-bottom: 12px;
}

.section-heading p {
    color: #777;
}

/* ABOUT */
#about {
    padding: 80px 8%;
    display: flex;
    align-items: center;
    gap: 50px;
}

.about-img {
    width: 48%;
    height: 350px;
    object-fit: cover;
    border-radius: 15px;
}

.about-content {
    flex: 1;
}

.about-content h2 {
    color: #a45c29;
    font-size: 38px;
    margin-bottom: 20px;
}

.about-content p {
    line-height: 1.9;
    color: #65564b;
    margin-bottom: 25px;
}

/* MENU */
#menu {
    padding: 80px 7%;
    background: #f5eadb;
}

.menu-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 28px;
}

.food-card {
    width: 250px;
    background: white;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 5px 20px #00000015;
    transition: .3s;
    text-align: center;
}

.food-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 10px 25px #00000025;
}

.food-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
}

.food-card h3 {
    margin: 17px 5px 10px;
}

.food-card p {
    color: #b56b25;
    font-size: 22px;
    font-weight: bold;
    margin-bottom: 18px;
}

/* GALLERY */
#gallery {
    padding: 80px 7%;
}

.gallery-container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 18px;
}

.gallery-container img {
    width: 100%;
    height: 210px;
    object-fit: cover;
    border-radius: 12px;
    transition: .3s;
}

.gallery-container img:hover {
    transform: scale(1.04);
}

/* CONTACT */
#contact {
    padding: 70px 7%;
    background: #21150f;
    color: white;
    text-align: center;
}

#contact h2 {
    color: #e8ad50;
    font-size: 38px;
    margin-bottom: 15px;
}

.contact-container {
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
    gap: 30px;
    margin-top: 40px;
}

.contact-box h3 {
    color: #e8ad50;
    margin-bottom: 12px;
}

.contact-box p {
    color: #ddd;
    line-height: 1.7;
}

/* FOOTER */
footer {
    background: #120c08;
    color: white;
    text-align: center;
    padding: 25px;
}

footer span {
    color: #e8ad50;
}

/* RESPONSIVE */
@media(max-width: 768px) {
    header {
        flex-direction: column;
    }

    nav {
        text-align: center;
    }

    nav a {
        display: inline-block;
        margin: 7px;
    }

    .hero h1 {
        font-size: 43px;
    }

    #about {
        flex-direction: column;
    }

    .about-img {
        width: 100%;
    }

    .gallery-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media(max-width: 450px) {
    .gallery-container {
        grid-template-columns: 1fr;
    }
}
</style>
</head>

<body>

<!-- NAVBAR -->
<header>
    <div class="logo">ROYAL TASTE</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#menu">Menu</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
    </nav>

    <a href="#contact" class="header-btn">Book a Table</a>
</header>

<!-- HOME -->
<section id="home">
    <div class="hero">
        <h3>Welcome to Royal Taste</h3>
        <h1>Delicious Food<br>Made With Love</h1>
        <p>
            Experience the taste of happiness.
            Enjoy fresh ingredients, amazing flavours
            and unforgettable dining moments.
        </p>
        <a href="#menu" class="main-btn">Explore Our Menu →</a>
    </div>
</section>

<!-- ABOUT -->
<section id="about">

    <img class="about-img"
    src="https://images.unsplash.com/photo-1416339306562-f3d12fefd36f?w=900"
    alt="Restaurant dining area">

    <div class="about-content">
        <h2>Discover Our Story</h2>

        <p>
            Welcome to Royal Taste Restaurant!
            We believe that great food brings people together.
            Our chefs prepare every dish with fresh ingredients,
            passion and care.
            Visit us and enjoy a wonderful dining experience
            with your family and friends.
        </p>

        <a href="#menu" class="main-btn">View Our Menu</a>
    </div>

</section>

<!-- MENU -->
<section id="menu">

    <div class="section-heading">
        <h2>Our Special Menu</h2>
        <p>Fresh ingredients. Amazing taste. Great memories.</p>
    </div>

    <div class="menu-container">

        <div class="food-card">
            <img
            src="https://images.unsplash.com/photo-1504674900247-0877df9cc836?w=600"
            alt="Special Indian meal">
            <h3>Special Indian Meal</h3>
            <p>₹180</p>
        </div>

        <div class="food-card">
            <img
            src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=600"
            alt="Cheese Pizza">
            <h3>Cheese Pizza</h3>
            <p>₹220</p>
        </div>

        <div class="food-card">
            <img
            src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600"
            alt="Chicken Burger">
            <h3>Chicken Burger</h3>
            <p>₹120</p>
        </div>

        <div class="food-card">
            <img
            src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=600"
            alt="Pasta">
            <h3>Special Pasta</h3>
            <p>₹160</p>
        </div>

    </div>
</section>

<!-- GALLERY -->
<section id="gallery">

    <div class="section-heading">
        <h2>Food Gallery</h2>
        <p>A little look at our delicious creations.</p>
    </div>

    <div class="gallery-container">

        <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=600" alt="Pizza">

        <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600" alt="Burger">

        <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=600" alt="Pasta">

        <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=600" alt="Restaurant">

    </div>

</section>

<!-- CONTACT -->
<section id="contact">

    <h2>Contact Us</h2>
    <p>We are always happy to serve you!</p>

    <div class="contact-container">

        <div class="contact-box">
            <h3>Our Address</h3>
            <p>Chennai, Tamil Nadu</p>
        </div>

        <div class="contact-box">
            <h3>Phone Number</h3>
            <p>+91 98765 43210</p>
        </div>

        <div class="contact-box">
            <h3>Email Address</h3>
            <p>food@gmail.com</p>
        </div>

        <div class="contact-box">
            <h3>Opening Hours</h3>
            <p>Monday - Sunday</p>
            <p>10 AM - 10 PM</p>
        </div>

    </div>

</section>

<!-- FOOTER -->
<footer>
    <h2>ROYAL <span>TASTE</span></h2>
    <p>© 2026 Royal Taste Restaurant. All Rights Reserved.</p>
</footer>

</body>
</html>

```

## OUTPUT:
![alt text](<Screenshot 2026-12-02 174754.png>)
![alt text](<Screenshot 2026-12-02 174830.png>)
![alt text](<Screenshot 2026-12-02 174847.png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
