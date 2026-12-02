# Ex.07 Restaurant Website
## Date:02/12/2026
## REF:26018281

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
~~~
<!DOCTYPE html>
<html>
<head>
    <title>Foodie Restaurant</title>

    <style>
        body {
            margin: 0;
            font-family: Arial;
            background-color: #f8f5e9;
        }

        header {
            background-color: orangered;
            color: white;
            text-align: center;
            padding: 20px;
        }

        nav {
            background-color: #333;
            text-align: center;
            padding: 12px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
        }

        .welcome {
            text-align: center;
            padding: 30px;
            background-color: #f5e6c8;
        }

        .menu {
            text-align: center;
            padding: 20px;
        }

        .container {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        .card {
            background-color: white;
            width: 150px;
            padding: 12px;
            border-radius: 8px;
            text-align: center;
            box-shadow: 0 2px 5px gray;
        }

        .card img {
            width: 100%;
            height: 100px;
            border-radius: 5px;
        }

        button {
            background-color: orangered;
            color: white;
            border: none;
            padding: 8px 15px;
            cursor: pointer;
        }

        .cart {
            padding: 20px;
        }
    </style>
</head>

<body>

<header>
    <h2>🍴 Foodie Restaurant</h2>
    <p>Delicious Food, Happy Life!</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#menu">Menu</a>
    <a href="#cart">Cart</a>
</nav>

<div class="welcome">
    <h3>Welcome to Foodie Restaurant</h3>
    <p>Enjoy delicious and fresh food with us!</p>
</div>

<div class="menu" id="menu">
    <h3>Our Food Menu</h3>

    <div class="container">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=300">
            <h4>Burger</h4>
            <p>₹150</p>
            <button onclick="addCart('Burger',150)">Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo- pizza">
            <h4>Pizza</h4>
            <p>₹200</p>
            <button onclick="addCart('Pizza',200)">Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1563379091339-03246963d96c?w=300">
            <h4>Biryani</h4>
            <p>₹180</p>
            <button onclick="addCart('Biryani',180)">Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1547592180-85f173990554?w=300">
            <h4>Meals</h4>
            <p>₹100</p>
            <button onclick="addCart('Meals',100)">Add to Cart</button>
        </div>

    </div>
</div>

<div class="cart" id="cart">
    <h3>🛒 Your Cart</h3>
    <ul id="cartItems"></ul>
    <h4 id="total">Total: ₹0</h4>
    <button onclick="placeOrder()">Place Order</button>
</div>

<script>
    let total = 0;

    function addCart(name, price) {
        let item = document.createElement("li");
        item.innerHTML = name + " - ₹" + price;

        document.getElementById("cartItems").appendChild(item);

        total = total + price;

        document.getElementById("total").innerHTML =
            "Total: ₹" + total;
    }

    function placeOrder() {
        alert("Your Order Placed Successfully!");
    }
</script>

</body>
</html>
~~~

## OUTPUT:

<img width="998" height="522" alt="Screenshot 2026-12-02 193733" src="https://github.com/user-attachments/assets/1f4a53cd-69a7-426b-a9d5-47567a3389ec" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
