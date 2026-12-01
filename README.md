# Ex.05 Restaurant Website
# Date:1.12.2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
admin.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Spice Route Bistro | Administration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>The Spice Route Bistro</h1>
        <nav>
            <ul>
                <li><a href="index.html">Home</a></li>
                <li><a href="menu.html">Menu</a></li>
                <li><a href="admin.html" class="active">Administration</a></li>
                <li><a href="contact.html">Contact Us</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <h2 class="section-title">Leadership &amp; Administration Team</h2>

        <section class="admin-grid">
            <!-- Person 1 -->
            <div class="admin-card">
                <img src="https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&w=400&q=80" alt="Arjun Mehta">
                <h3>SHAJID</h3>
                <span>Founder &amp; Managing Director</span>
            </div>

            <!-- Person 2 -->
            <div class="admin-card">
                <img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=400&q=80" alt="Vikram Nair">
                <h3>UKKAS</h3>
                <span>Executive Head Chef</span>
            </div>

            <!-- Person 3 -->
            <div class="admin-card">
                <img src="https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=400&q=80" alt="Priya Sundaram">
                <h3>Priya</h3>
                <span>General Operations Manager</span>
            </div>

            <!-- Person 4 -->
            <div class="admin-card">
                <img src="https://images.unsplash.com/photo-1583394293214-28ded15ee548?auto=format&fit=crop&w=400&q=80" alt="Rohan Kulkarni">
                <h3>Chef Rohan Kulkarni</h3>
                <span>Sous Chef &amp; Menu Curator</span>
            </div>

            <!-- Person 5 -->
            <div class="admin-card">
                <img src="https://images.unsplash.com/photo-1580489944761-15a19d654956?auto=format&fit=crop&w=400&q=80" alt="Ananya Verma">
                <h3>HARISH</h3>
                <span>Guest Relations &amp; Events Head</span>
            </div>

            <!-- Person 6 -->
            <div class="admin-card">
                <img src="https://images.unsplash.com/photo-1519085360753-af0119f7cbe7?auto=format&fit=crop&w=400&q=80" alt="Karthik Subramanian">
                <h3>Karthik Subramanian</h3>
                <span>Supply Chain &amp; Quality Manager</span>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 The Spice Route Bistro | Designed and Developed by <span>[Your Name]</span></p>
    </footer>

</body>
</html>
```
index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Spice Route Bistro | Home</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>The Spice Route Bistro</h1>
        <nav>
            <ul>
                <li><a href="index.html" class="active">Home</a></li>
                <li><a href="menu.html">Menu</a></li>
                <li><a href="admin.html">Administration</a></li>
                <li><a href="contact.html">Contact Us</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <!-- Banner Section -->
        <section class="banner">
            <h2>30% Off Weekend Feast Special</h2>
            <p>Experience authentic spices, wood-fired delicacies, and handcrafted recipes prepared fresh every day using locally sourced ingredients.</p>
            <a href="menu.html" class="btn">Explore Our Menu</a>
        </section>

        <!-- Three-Column Feature Section -->
        <section class="home-cards">
            <div class="card">
                <h3>Our Signature Menu</h3>
                <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=600&q=80" alt="Signature Dishes">
                <p>Discover over a dozen chef-curated dishes ranging from sizzling platters to traditional slow-cooked favorites.</p>
                <a href="menu.html">See our full menu &rarr;</a>
            </div>

            <div class="card">
                <h3>Book a Table</h3>
                <img src="https://images.unsplash.com/photo-1550966871-3ed3cdb5ed0c?auto=format&fit=crop&w=600&q=80" alt="Dining Table">
                <p>Planning a family dinner or business lunch? Reserve your preferred table in advance for seamless hospitality.</p>
                <a href="contact.html">Book your table now &rarr;</a>
            </div>

            <div class="card">
                <h3>Opening Hours</h3>
                <img src="https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=600&q=80" alt="Restaurant Interior">
                <p>
                    <strong>Mon - Fri:</strong> 11:00 AM – 10:30 PM<br>
                    <strong>Saturday:</strong> 10:00 AM – 11:30 PM<br>
                    <strong>Sunday:</strong> 10:00 AM – 11:00 PM
                </p>
                <a href="admin.html">Meet our team &rarr;</a>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 The Spice Route Bistro | Designed and Developed by <span>[Your Name]</span></p>
    </footer>

</body>
</html>
```
menu.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Spice Route Bistro | Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>The Spice Route Bistro</h1>
        <nav>
            <ul>
                <li><a href="index.html">Home</a></li>
                <li><a href="menu.html" class="active">Menu</a></li>
                <li><a href="admin.html">Administration</a></li>
                <li><a href="contact.html">Contact Us</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <h2 class="section-title">Our Culinary Menu</h2>

        <section class="menu-grid">
            <!-- Item 1 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?auto=format&fit=crop&w=500&q=80" alt="Wood-Fired Margherita Pizza">
                <h3>Wood-Fired Margherita</h3>
                <p>San Marzano tomatoes, fresh mozzarella, and sweet basil.</p>
                <span class="price">₹349</span>
            </div>

            <!-- Item 2 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=500&q=80" alt="Smoky Bistro Burger">
                <h3>Smoky Bistro Burger</h3>
                <p>Flame-grilled patty, aged cheddar, caramelized onions, brioche bun.</p>
                <span class="price">₹299</span>
            </div>

            <!-- Item 3 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1563379091339-03b21ab4a4f8?auto=format&fit=crop&w=500&q=80" alt="Hyderabadi Dum Biryani">
                <h3>Royal Dum Biryani</h3>
                <p>Aromatic basmati rice layered with saffron and slow-cooked spices.</p>
                <span class="price">₹379</span>
            </div>

            <!-- Item 4 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1621996346565-e3dbc646d9a9?auto=format&fit=crop&w=500&q=80" alt="Creamy Alfredo Pasta">
                <h3>Truffle Alfredo Pasta</h3>
                <p>Fettuccine tossed in roasted garlic parmesan cream sauce.</p>
                <span class="price">₹329</span>
            </div>

            <!-- Item 5 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1599487488170-d11ec9c172f0?auto=format&fit=crop&w=500&q=80" alt="Tandoori Paneer Tikka">
                <h3>Tandoori Paneer Tikka</h3>
                <p>Char-grilled cottage cheese marinated in spiced yogurt.</p>
                <span class="price">₹279</span>
            </div>

            <!-- Item 6 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=500&q=80" alt="Herb Grilled Chicken">
                <h3>Herb Grilled Platter</h3>
                <p>Rosemary-infused grilled fillet with roasted seasonal vegetables.</p>
                <span class="price">₹449</span>
            </div>

            <!-- Item 7 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=500&q=80" alt="Mediterranean Bowl">
                <h3>Mediterranean Salad Bowl</h3>
                <p>Crisp greens, olives, feta cheese, chickpeas, and lemon vinaigrette.</p>
                <span class="price">₹249</span>
            </div>

            <!-- Item 8 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=500&q=80" alt="Butter Masala & Naan">
                <h3>Paneer Butter Masala</h3>
                <p>Velvety tomato-cashew gravy served with butter garlic naan.</p>
                <span class="price">₹319</span>
            </div>

            <!-- Item 9 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1551024601-bec78aea704b?auto=format&fit=crop&w=500&q=80" alt="Crispy Tacos">
                <h3>Spiced Street Tacos</h3>
                <p>Soft corn tortillas filled with salsa fresca, avocado, and lime crema.</p>
                <span class="price">₹269</span>
            </div>

            <!-- Item 10 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1547592166-23ac45744acd?auto=format&fit=crop&w=500&q=80" alt="Roasted Tomato Soup">
                <h3>Roasted Tomato Basil Soup</h3>
                <p>Slow-roasted plum tomatoes blended with cream and sourdough croutons.</p>
                <span class="price">₹189</span>
            </div>

            <!-- Item 11 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=500&q=80" alt="Dark Chocolate Truffle">
                <h3>Belgian Chocolate Tart</h3>
                <p>Rich 70% dark chocolate ganache in a crisp cocoa pastry crust.</p>
                <span class="price">₹229</span>
            </div>

            <!-- Item 12 -->
            <div class="menu-item">
                <img src="https://images.unsplash.com/photo-1513558161293-cdaf765ed2fd?auto=format&fit=crop&w=500&q=80" alt="Mango Mint Cooler">
                <h3>Saffron Mango Cooler</h3>
                <p>Chilled Alphonso mango nectar infused with fresh mint and lime.</p>
                <span class="price">₹159</span>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 The Spice Route Bistro | Designed and Developed by <span>[Your Name]</span></p>
    </footer>

</body>
</html>
```
contact.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Spice Route Bistro | Contact Us</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>The Spice Route Bistro</h1>
        <nav>
            <ul>
                <li><a href="index.html">Home</a></li>
                <li><a href="menu.html">Menu</a></li>
                <li><a href="admin.html">Administration</a></li>
                <li><a href="contact.html" class="active">Contact Us</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <h2 class="section-title">Contact Us &amp; Reservations</h2>

        <section class="contact-box">
            <div class="contact-info">
                <h3>Visit Our Restaurant</h3>
                <p><strong>Address:</strong><br>
                No. 42, Cathedral Road, Gopalapuram,<br>
                Chennai, Tamil Nadu – 600086, India</p>

                <p><strong>Phone:</strong><br>
                +91 44 2811 4590 / +91 98401 77234</p>

                <p><strong>Email:</strong><br>
                reservations@spiceroutebistro.in</p>

                <p><strong>Dining Hours:</strong><br>
                Monday – Sunday: 11:00 AM to 11:00 PM</p>
            </div>

            <div class="contact-form">
                <h3>Send Us a Message</h3>
                <form action="#" method="post">
                    <input type="text" name="name" placeholder="Your Full Name" required>
                    <input type="email" name="email" placeholder="Your Email Address" required>
                    <input type="tel" name="phone" placeholder="Your Phone Number" required>
                    <textarea name="message" rows="4" placeholder="Table reservation details or inquiry..." required></textarea>
                    <button type="submit">Submit Inquiry</button>
                </form>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 The Spice Route Bistro | Designed and Developed by <span>[Your Name]</span></p>
    </footer>

</body>
</html>
```
style.css
```
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: #FFFDF9;
    color: #222222;
    line-height: 1.6;
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

header {
    background-color: #2C1810;
    color: #FFFFFF;
    padding: 20px 0;
    text-align: center;
    border-bottom: 4px solid #E69D00;
}

header h1 {
    font-size: 2.4rem;
    letter-spacing: 2px;
    color: #E69D00;
    margin-bottom: 12px;
    text-transform: uppercase;
}

nav ul {
    list-style: none;
    display: flex;
    justify-content: center;
    gap: 30px;
}

nav ul li a {
    color: #FFFFFF;
    text-decoration: none;
    font-size: 1.05rem;
    font-weight: 600;
    padding: 8px 16px;
    border-radius: 4px;
    transition: background-color 0.3s, color 0.3s;
}

nav ul li a:hover,
nav ul li a.active {
    background-color: #C04000;
    color: #FFFFFF;
}
main {
    flex: 1;
    width: 90%;
    max-width: 1150px;
    margin: 30px auto;
}

.banner {
    background: linear-gradient(rgba(44, 24, 16, 0.72), rgba(44, 24, 16, 0.72)),
                url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=1400&q=80') center/cover no-repeat;
    color: #FFFFFF;
    padding: 80px 40px;
    border-radius: 10px;
    text-align: center;
    margin-bottom: 35px;
    border: 2px solid #E69D00;
}

.banner h2 {
    font-size: 2.5rem;
    color: #E69D00;
    margin-bottom: 15px;
}

.banner p {
    font-size: 1.15rem;
    max-width: 750px;
    margin: 0 auto 25px auto;
}

.btn {
    display: inline-block;
    background-color: #C04000;
    color: #FFFFFF;
    padding: 12px 26px;
    text-decoration: none;
    font-weight: bold;
    border-radius: 5px;
    border: 1px solid #E69D00;
}

.btn:hover {
    background-color: #E69D00;
    color: #2C1810;
}

.home-cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
}

.card {
    background-color: #FFFFFF;
    border: 1px solid #E0D5C8;
    border-top: 5px solid #C04000;
    border-radius: 8px;
    padding: 20px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.06);
}

.card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    border-radius: 6px;
    margin-bottom: 15px;
}

.card h3 {
    color: #2C1810;
    margin-bottom: 10px;
    font-size: 1.3rem;
}

.card p {
    font-size: 0.95rem;
    color: #444444;
    margin-bottom: 15px;
}

.card a {
    color: #C04000;
    font-weight: bold;
    text-decoration: none;
}

.card a:hover {
    text-decoration: underline;
}

/* Section Titles */
.section-title {
    text-align: center;
    font-size: 2rem;
    color: #2C1810;
    margin-bottom: 25px;
    padding-bottom: 10px;
    border-bottom: 3px solid #C04000;
}

/* Menu Grid */
.menu-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 22px;
}

.menu-item {
    background-color: #FFFFFF;
    border: 1px solid #E0D5C8;
    border-radius: 8px;
    padding: 15px;
    text-align: center;
    box-shadow: 0 3px 8px rgba(0, 0, 0, 0.05);
}

.menu-item img {
    width: 100%;
    height: 155px;
    object-fit: cover;
    border-radius: 6px;
    margin-bottom: 12px;
}

.menu-item h3 {
    font-size: 1.1rem;
    color: #2C1810;
    margin-bottom: 6px;
}

.menu-item p {
    font-size: 0.88rem;
    color: #555555;
    margin-bottom: 10px;
}

.price {
    display: inline-block;
    background-color: #2C1810;
    color: #E69D00;
    padding: 4px 12px;
    border-radius: 4px;
    font-weight: bold;
    font-size: 0.95rem;
}

.admin-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 28px;
}

.admin-card {
    background-color: #FFFFFF;
    border: 1px solid #E0D5C8;
    border-bottom: 5px solid #E69D00;
    border-radius: 8px;
    padding: 25px 20px;
    text-align: center;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.06);
}

.admin-card img {
    width: 135px;
    height: 135px;
    object-fit: cover;
    border-radius: 50%;
    border: 4px solid #C04000;
    margin-bottom: 15px;
}

.admin-card h3 {
    color: #2C1810;
    font-size: 1.25rem;
    margin-bottom: 5px;
}

.admin-card span {
    display: block;
    color: #C04000;
    font-weight: bold;
    font-size: 0.95rem;
}

/* Contact Page Layout */
.contact-box {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
    background-color: #FFFFFF;
    padding: 35px;
    border-radius: 8px;
    border: 1px solid #E0D5C8;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.06);
}

.contact-info h3,
.contact-form h3 {
    color: #C04000;
    margin-bottom: 15px;
    font-size: 1.4rem;
}

.contact-info p {
    margin-bottom: 12px;
    font-size: 1.05rem;
}

.contact-form input,
.contact-form textarea {
    width: 100%;
    padding: 10px;
    margin-bottom: 15px;
    border: 1px solid #CCCCCC;
    border-radius: 4px;
    font-size: 1rem;
}

.contact-form button {
    background-color: #C04000;
    color: #FFFFFF;
    border: none;
    padding: 12px 24px;
    font-size: 1rem;
    font-weight: bold;
    border-radius: 4px;
    cursor: pointer;
}

.contact-form button:hover {
    background-color: #2C1810;
}

/* Footer */
footer {
    background-color: #2C1810;
    color: #FFFFFF;
    text-align: center;
    padding: 18px 0;
    margin-top: 40px;
    border-top: 4px solid #C04000;
    font-size: 0.95rem;
}

footer span {
    color: #E69D00;
    font-weight: bold;
}

/* Responsive Adjustments */
@media (max-width: 900px) {
    .menu-grid { grid-template-columns: repeat(2, 1fr); }
    .home-cards, .admin-grid { grid-template-columns: repeat(2, 1fr); }
    .contact-box { grid-template-columns: 1fr; }
}

@media (max-width: 600px) {
    .menu-grid, .home-cards, .admin-grid { grid-template-columns: 1fr; }
    nav ul { flex-direction: column; gap: 10px; }
}
```
# OUTPUT:

![alt text](<Screenshot 2026-12-01 193410.png>)

![alt text](<Screenshot 2026-12-01 193421.png>)

![alt text](<Screenshot 2026-12-01 193431.png>)

![alt text](<Screenshot 2026-12-01 193559.png>)

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
