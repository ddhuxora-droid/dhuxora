<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DHUXORA – Your World. Your Choice.</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #0f172a;
            --secondary: #1e293b;
            --accent: #f59e0b;
            --accent-hover: #d97706;
            --bg-light: #f8fafc;
            --text-dark: #1e293b;
            --text-muted: #64748b;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background-color: var(--bg-light);
            color: var(--text-dark);
        }

        /* Header & Navbar */
        header {
            background-color: var(--primary);
            color: white;
            padding: 15px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        .brand {
            display: flex;
            flex-direction: column;
        }

        .logo {
            font-size: 26px;
            font-weight: 700;
            letter-spacing: 2px;
            color: #fff;
            line-height: 1.1;
        }

        .logo span {
            color: var(--accent);
        }

        .tagline {
            font-size: 11px;
            color: #cbd5e1;
            letter-spacing: 0.8px;
        }

        .search-bar {
            flex: 1;
            max-width: 420px;
            margin: 0 20px;
        }

        .search-bar input {
            width: 100%;
            padding: 10px 18px;
            border-radius: 25px;
            border: none;
            outline: none;
            font-size: 14px;
        }

        .cart-btn {
            background-color: var(--accent);
            color: var(--primary);
            border: none;
            padding: 10px 20px;
            border-radius: 25px;
            cursor: pointer;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: 0.3s;
        }

        .cart-btn:hover {
            background-color: var(--accent-hover);
            color: white;
        }

        /* Hero Banner */
        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            text-align: center;
            padding: 70px 20px;
            border-bottom: 4px solid var(--accent);
        }

        .hero h1 {
            font-size: 44px;
            letter-spacing: 2px;
            margin-bottom: 8px;
        }

        .hero h1 span {
            color: var(--accent);
        }

        .hero .hero-tagline {
            font-size: 20px;
            font-weight: 500;
            color: #f8fafc;
            margin-bottom: 12px;
        }

        .hero p {
            font-size: 15px;
            color: #94a3b8;
            max-width: 600px;
            margin: 0 auto 25px;
        }

        .hero-btn {
            background-color: var(--accent);
            color: var(--primary);
            padding: 12px 32px;
            text-decoration: none;
            border-radius: 30px;
            font-weight: 600;
            display: inline-block;
            transition: 0.3s;
        }

        .hero-btn:hover {
            background-color: var(--accent-hover);
            color: white;
            transform: translateY(-2px);
        }

        /* Categories */
        .category-section {
            padding: 35px 5% 10px;
            text-align: center;
        }

        .category-section h2 {
            font-size: 22px;
            margin-bottom: 18px;
            color: var(--primary);
        }

        .categories {
            display: flex;
            justify-content: center;
            gap: 12px;
            flex-wrap: wrap;
        }

        .cat-btn {
            padding: 9px 18px;
            border: 1.5px solid var(--secondary);
            background: white;
            color: var(--secondary);
            border-radius: 25px;
            cursor: pointer;
            font-size: 13px;
            font-weight: 600;
            transition: 0.3s;
        }

        .cat-btn.active, .cat-btn:hover {
            background: var(--primary);
            color: var(--accent);
            border-color: var(--primary);
        }

        /* Product Grid */
        .container {
            padding: 30px 5% 60px;
            max-width: 1350px;
            margin: auto;
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
            gap: 25px;
        }

        .product-card {
            background: white;
            border-radius: 14px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.06);
            transition: transform 0.3s, box-shadow 0.3s;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            border: 1px solid #e2e8f0;
        }

        .product-card:hover {
            transform: translateY(-6px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.12);
        }

        .product-img {
            width: 100%;
            height: 220px;
            object-fit: cover;
        }

        .product-info {
            padding: 18px;
        }

        .product-cat {
            font-size: 11px;
            color: var(--accent-hover);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .product-title {
            font-size: 17px;
            font-weight: 600;
            margin: 6px 0;
            color: var(--primary);
        }

        .product-price {
            font-size: 18px;
            color: var(--text-dark);
            font-weight: 700;
            margin-bottom: 14px;
        }

        .add-btn {
            width: 100%;
            padding: 10px;
            background-color: var(--primary);
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            transition: 0.3s;
        }

        .add-btn:hover {
            background-color: var(--accent);
            color: var(--primary);
        }

        /* Cart Sidebar Modal */
        .cart-modal {
            display: none;
            position: fixed;
            top: 0;
            right: 0;
            width: 100%;
            max-width: 420px;
            height: 100%;
            background: white;
            box-shadow: -5px 0 25px rgba(0,0,0,0.25);
            z-index: 2000;
            padding: 20px;
            flex-direction: column;
            justify-content: space-between;
        }

        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #e2e8f0;
            padding-bottom: 12px;
        }

        .close-cart {
            background: none;
            border: none;
            font-size: 28px;
            cursor: pointer;
            color: var(--text-muted);
        }

        .cart-items {
            flex: 1;
            overflow-y: auto;
            margin: 12px 0;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px 0;
            border-bottom: 1px solid #f1f5f9;
        }

        .remove-btn {
            color: #ef4444;
            background: none;
            border: none;
            cursor: pointer;
            font-size: 13px;
            font-weight: 600;
        }

        .customer-details {
            margin-bottom: 12px;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .customer-details input {
            width: 100%;
            padding: 8px 12px;
            border: 1px solid #cbd5e1;
            border-radius: 6px;
            font-size: 13px;
        }

        .cart-footer {
            border-top: 1px solid #e2e8f0;
            padding-top: 12px;
        }

        .total-price {
            font-size: 19px;
            font-weight: 700;
            margin-bottom: 12px;
            display: flex;
            justify-content: space-between;
        }

        .whatsapp-btn {
            width: 100%;
            padding: 12px;
            background-color: #25D366;
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 15px;
            font-weight: 600;
            cursor: pointer;
            transition: 0.3s;
        }

        .whatsapp-btn:hover {
            background-color: #1ebe5d;
        }

        /* Footer */
        footer {
            background: var(--primary);
            color: white;
            text-align: center;
            padding: 30px 20px;
        }

        footer h3 {
            letter-spacing: 1.5px;
            margin-bottom: 5px;
        }

        footer p {
            font-size: 13px;
            color: #94a3b8;
        }

        @media (max-width: 768px) {
            .search-bar { display: none; }
            .hero h1 { font-size: 32px; }
            .hero .hero-tagline { font-size: 17px; }
        }
    </style>
</head>
<body>

    <!-- Header / Navbar -->
    <header>
        <div class="brand">
            <div class="logo">DHUX<span>ORA</span></div>
            <div class="tagline">Your World. Your Choice.</div>
        </div>
        <div class="search-bar">
            <input type="text" id="searchInput" placeholder="Search gadgets, watches, fashion, gifts..." onkeyup="searchProducts()">
        </div>
        <button class="cart-btn" onclick="toggleCart()">
            🛒 Cart (<span id="cartCount">0</span>)
        </button>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h1>DHUX<span>ORA</span></h1>
        <div class="hero-tagline">Your World. Your Choice.</div>
        <p>Explore curated collections in Electronics, Mobile Accessories, Watches, Fashion, Home Living & Exclusive Gifts.</p>
        <a href="#products" class="hero-btn">Explore Collection</a>
    </section>

    <!-- Categories -->
    <section class="category-section" id="products">
        <h2>Shop by Category</h2>
        <div class="categories">
            <button class="cat-btn active" onclick="filterProducts('All', this)">All Products</button>
            <button class="cat-btn" onclick="filterProducts('Electronics & Gadgets', this)">Electronics & Gadgets</button>
            <button class="cat-btn" onclick="filterProducts('Mobile Accessories', this)">Mobile Accessories</button>
            <button class="cat-btn" onclick="filterProducts('Watches & Lifestyle', this)">Watches & Lifestyle</button>
            <button class="cat-btn" onclick="filterProducts('Fashion & Accessories', this)">Fashion & Accessories</button>
            <button class="cat-btn" onclick="filterProducts('Home & Living', this)">Home & Living</button>
            <button class="cat-btn" onclick="filterProducts('Gifts & More', this)">Gifts & More</button>
        </div>
    </section>

    <!-- Product Listing -->
    <div class="container">
        <div class="product-grid" id="productGrid">
            <!-- Products loaded dynamically -->
        </div>
    </div>

    <!-- Shopping Cart Sidebar -->
    <div class="cart-modal" id="cartModal">
        <div>
            <div class="cart-header">
                <h3>Your Shopping Cart</h3>
                <button class="close-cart" onclick="toggleCart()">×</button>
            </div>
            <div class="cart-items" id="cartItems">
                <p style="color:#64748b; font-size:14px;">Your cart is currently empty.</p>
            </div>
        </div>
        <div class="cart-footer">
            <div class="customer-details">
                <input type="text" id="custName" placeholder="Your Name (உங்கள் பெயர்)">
                <input type="text" id="custAddress" placeholder="Delivery Address (முகவரி)">
            </div>
            <div class="total-price">
                <span>Total:</span>
                <span>Rs. <span id="totalPrice">0</span></span>
            </div>
            <button class="whatsapp-btn" onclick="checkoutWhatsApp()">
                📲 Order via WhatsApp
            </button>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <h3>DHUXORA</h3>
        <p>Your World. Your Choice.</p>
        <p style="margin-top: 10px;">&copy; 2026 DHUXORA. All Rights Reserved.</p>
    </footer>

    <script>
        // Sample Products for all 6 DHUXORA Categories
        const products = [
            // Electronics & Gadgets
            { id: 1, name: "Noise Cancelling Wireless Earbuds", category: "Electronics & Gadgets", price: 5900, image: "https://images.unsplash.com/photo-1590658268037-6bf12165a8df?w=500" },
            { id: 2, name: "Portable Mini Bluetooth Speaker", category: "Electronics & Gadgets", price: 4200, image: "https://images.unsplash.com/photo-1608043152269-423dbba4e7e1?w=500" },
            
            // Mobile Accessories
            { id: 3, name: "MagSafe Fast Wireless Power Bank", category: "Mobile Accessories", price: 6500, image: "https://images.unsplash.com/photo-1609091839311-d5365f9ff1c5?w=500" },
            { id: 4, name: "Braided 65W Fast Charging Cable", category: "Mobile Accessories", price: 1450, image: "https://images.unsplash.com/photo-1583863788434-e58a36330cf0?w=500" },

            // Watches & Lifestyle
            { id: 5, name: "Chronograph Classic Leather Watch", category: "Watches & Lifestyle", price: 8900, image: "https://images.unsplash.com/photo-1524592094714-0f0654e20314?w=500" },
            { id: 6, name: "AMOLED Fitness Smart Watch", category: "Watches & Lifestyle", price: 7500, image: "https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500" },

            // Fashion & Accessories
            { id: 7, name: "UV400 Polarized Aviator Sunglasses", category: "Fashion & Accessories", price: 2800, image: "https://images.unsplash.com/photo-1572635196237-14b3f281503f?w=500" },
            { id: 8, name: "Minimalist Slim Leather Wallet", category: "Fashion & Accessories", price: 2400, image: "https://images.unsplash.com/photo-1627123424574-724758594e93?w=500" },

            // Home & Living
            { id: 9, name: "Modern Touch LED Desk Lamp", category: "Home & Living", price: 3600, image: "https://images.unsplash.com/photo-1507473885765-e6ed057f782c?w=500" },
            { id: 10, name: "Aroma Ultrasonic Diffuser", category: "Home & Living", price: 4500, image: "https://images.unsplash.com/photo-1602928321679-560bb453f190?w=500" },

            // Gifts & More
            { id: 11, name: "Luxury Executive Gift Box Set", category: "Gifts & More", price: 5500, image: "https://images.unsplash.com/photo-1549465220-1a8b9238cd48?w=500" },
            { id: 12, name: "Insulated Travel Coffee Tumbler", category: "Gifts & More", price: 2900, image: "https://images.unsplash.com/photo-1517256064527-09c73fc73e38?w=500" }
        ];

        let cart = [];

        // Render Products
        function displayProducts(items) {
            const grid = document.getElementById('productGrid');
            if (items.length === 0) {
                grid.innerHTML = "<p>No products found matching your search.</p>";
                return;
            }
            grid.innerHTML = items.map(product => `
                <div class="product-card">
                    <img src="${product.image}" alt="${product.name}" class="product-img">
                    <div class="product-info">
                        <div class="product-cat">${product.category}</div>
                        <div class="product-title">${product.name}</div>
                        <div class="product-price">Rs. ${product.price.toLocaleString()}</div>
                        <button class="add-btn" onclick="addToCart(${product.id})">Add to Cart</button>
                    </div>
                </div>
            `).join('');
        }

        // Filter Products by Category
        function filterProducts(category, btn) {
            document.querySelectorAll('.cat-btn').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');

            if (category === 'All') {
                displayProducts(products);
            } else {
                const filtered = products.filter(p => p.category === category);
                displayProducts(filtered);
            }
        }

        // Search Products
        function searchProducts() {
            const query = document.getElementById('searchInput').value.toLowerCase();
            const filtered = products.filter(p => 
                p.name.toLowerCase().includes(query) || 
                p.category.toLowerCase().includes(query)
            );
            displayProducts(filtered);
        }

        // Cart Functions
        function addToCart(id) {
            const item = products.find(p => p.id === id);
            cart.push(item);
            updateCart();
        }

        function removeFromCart(index) {
            cart.splice(index, 1);
            updateCart();
        }

        function updateCart() {
            document.getElementById('cartCount').innerText = cart.length;
            const cartItems = document.getElementById('cartItems');
            const totalPrice = document.getElementById('totalPrice');

            if (cart.length === 0) {
                cartItems.innerHTML = '<p style="color:#64748b; font-size:14px;">Your cart is currently empty.</p>';
                totalPrice.innerText = "0";
                return;
            }

            let total = 0;
            cartItems.innerHTML = cart.map((item, index) => {
                total += item.price;
                return `
                    <div class="cart-item">
                        <div>
                            <strong style="font-size:14px;">${item.name}</strong><br>
                            <small style="color:#64748b;">Rs. ${item.price.toLocaleString()}</small>
                        </div>
                        <button class="remove-btn" onclick="removeFromCart(${index})">Remove</button>
                    </div>
                `;
            }).join('');

            totalPrice.innerText = total.toLocaleString();
        }

        function toggleCart() {
            const modal = document.getElementById('cartModal');
            modal.style.display = modal.style.display === 'flex' ? 'none' : 'flex';
        }

        // Checkout via WhatsApp
        function checkoutWhatsApp() {
            if (cart.length === 0) {
                alert("Please add items to your cart first!");
                return;
            }

            const name = document.getElementById('custName').value.trim();
            const address = document.getElementById('custAddress').value.trim();

            if (!name || !address) {
                alert("Please enter your Name and Delivery Address.");
                return;
            }

            // உங்களின் WhatsApp இலக்கத்தை இங்கே மாற்றவும் (உதாரணம்: 94771234567)
            const phoneNumber = "94770000000"; 
            
            let message = `*NEW ORDER - DHUXORA*%0A`;
            message += `_Your World. Your Choice._%0A%0A`;
            message += `*Customer:* ${name}%0A`;
            message += `*Address:* ${address}%0A%0A`;
            message += `*Order Items:*%0A`;

            let total = 0;
            cart.forEach((item, i) => {
                message += `${i + 1}. ${item.name} - Rs. ${item.price.toLocaleString()}%0A`;
                total += item.price;
            });

            message += `%0A*Total Amount: Rs. ${total.toLocaleString()}*`;

            window.open(`https://wa.me/${phoneNumber}?text=${message}`, '_blank');
        }

        // Load Initial Products
        displayProducts(products);
    </script>
</body>
</html>

