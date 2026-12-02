# Ex.07 Restaurant Website
## Date: 2/12/2026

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
index.html:
<!DOCTYPE html>
<html>
<head>
    <title>Foodie's Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header>
        <h1>Foodie's Restaurant</h1>
        <p>Delicious Food, Happy Moments!</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#menu">Menu</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </nav>

    <section id="home" class="welcome">
        <h2>Welcome to Our Restaurant</h2>
        <p>Enjoy delicious and fresh food with us.</p>
        <button onclick="location.href='#menu'">
            Explore Menu
        </button>
    </section>

    <section id="menu">
        <h2>Our Food Menu</h2>

        <div class="food-container">

            <div class="food">
                <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=500"
                alt="Burger">
                <h3>Burger</h3>
                <p>Price: ₹120</p>
            </div>

            <div class="food">
                <img src="https://images.unsplash.com/photo- pizza"
                alt="Pizza">
                <h3>Pizza</h3>
                <p>Price: ₹250</p>
            </div>

            <div class="food">
                <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?w=500"
                alt="Grilled Food">
                <h3>Grilled Food</h3>
                <p>Price: ₹180</p>
            </div>

        </div>
    </section>

    <section id="services">
        <h2>Our Services</h2>
        <p>🍽 Dine-in</p>
        <p>🛵 Home Delivery</p>
        <p>🎉 Party Orders</p>
    </section>

    <section id="contact">
        <h2>Contact Us</h2>
        <p>Email: foodies@gmail.com</p>
        <p>Phone: 9876543210</p>
        <p>Address: Chennai, Tamil Nadu</p>
    </section>

    <footer>
        <p>© 2026 Foodie's Restaurant. All Rights Reserved.</p>
    </footer>

</body>
</html>

style.css:
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #fff8f0;
    color: #333;
    text-align: center;
}

header {
    background-color: #8b0000;
    color: white;
    padding: 30px;
}

header h1 {
    font-size: 35px;
}

nav {
    background-color: #333;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 20px;
    font-size: 18px;
}

nav a:hover {
    color: orange;
}

.welcome {
    background-color: #ffe0b2;
    padding: 60px 20px;
}

.welcome h2 {
    font-size: 30px;
    margin-bottom: 15px;
}

button {
    background-color: #8b0000;
    color: white;
    border: none;
    padding: 12px 25px;
    margin-top: 20px;
    cursor: pointer;
    border-radius: 5px;
}

section {
    padding: 35px 20px;
}

section h2 {
    color: #8b0000;
    margin-bottom: 25px;
}

.food-container {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

.food {
    background-color: white;
    width: 250px;
    padding: 15px;
    border-radius: 10px;
    box-shadow: 0 2px 8px gray;
}

.food img {
    width: 100%;
    height: 160px;
    object-fit: cover;
    border-radius: 8px;
}

.food h3 {
    margin: 12px;
}

.food p {
    color: green;
}

#services {
    background-color: #ffe0b2;
}

#services p {
    margin: 12px;
}

footer {
    background-color: #333;
    color: white;
    padding: 20px;
}


## OUTPUT:
<img width="1902" height="967" alt="Screenshot 2026-12-02 102006" src="https://github.com/user-attachments/assets/3516c23b-c150-4340-be32-2050f45fb6b2" />
<img width="1897" height="941" alt="Screenshot 2026-12-02 102018" src="https://github.com/user-attachments/assets/6cf00cfc-fd75-47fc-bf3c-134f00b09054" />




## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
