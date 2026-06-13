<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CURA | Selects</title>
    <style>
        body {
            font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
            background-color: #f8f8f8;
            margin: 0;
            padding: 0;
            padding-bottom: 70px;
        }

        /* Navbar */
        .navbar {
            background: #ffffff;
            color: #000;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid #e0e0e0;
        }
        .logo {
            font-size: 22px;
            font-weight: 700;
            letter-spacing: 4px;
            text-transform: uppercase;
        }

        /* Banner */
        .banner {
            background-color: #fff;
            margin: 10px;
            overflow: hidden;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
            text-align: center;
            position: relative;
        }
        .banner img {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }
        .banner-text {
            position: absolute;
            bottom: 15px;
            left: 15px;
            background: rgba(0, 0, 0, 0.7);
            color: white;
            padding: 5px 12px;
            font-size: 12px;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        /* Categories */
        .categories {
            display: flex;
            overflow-x: auto;
            padding: 10px;
            background: white;
            margin-bottom: 10px;
            border-bottom: 1px solid #eee;
        }
        .categories::-webkit-scrollbar { display: none; }
        .cat-pill {
            background-color: #fff;
            color: #555;
            padding: 8px 16px;
            border: 1px solid #ddd;
            margin-right: 10px;
            font-size: 11px;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        .cat-pill.active { background-color: #000; color: #fff; border: none; }

        /* Grid */
        .product-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            padding: 0 10px;
        }

        /* Card */
        .product-card {
            background: white;
            overflow: hidden;
            border: 1px solid #eee;
            padding-bottom: 10px;
            position: relative;
        }
        .product-card img {
            width: 100%;
            height: 190px;
            object-fit: cover;
        }
        .discount-badge {
            position: absolute;
            top: 8px;
            right: 8px;
            background-color: #000;
            color: white;
            font-size: 9px;
            padding: 3px 6px;
            font-weight: bold;
        }
        .product-details { padding: 10px; }
        .brand { color: #999; font-size: 10px; text-transform: uppercase; letter-spacing: 1px; }
        .title { font-size: 12px; color: #333; margin: 5px 0; font-weight: 600; }
        .price-row { display: flex; align-items: center; gap: 6px; margin-top: 5px; }
        .new-price { font-size: 13px; font-weight: bold; }
        .old-price { font-size: 10px; color: #aaa; text-decoration: line-through; }
        
        .buy-btn {
            display: block;
            text-align: center;
            background-color: #fff;
            border: 1px solid #000;
            color: #000;
            text-decoration: none;
            padding: 8px;
            font-size: 10px;
            font-weight: bold;
            margin: 10px 10px 0;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        .buy-btn:hover { background-color: #000; color: #fff; }

        /* Bottom Nav */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            width: 100%;
            background: white;
            display: flex;
            justify-content: space-around;
            padding: 12px 0;
            border-top: 1px solid #eee;
        }
        .nav-item { text-align: center; color: #888; font-size: 9px; font-weight: bold; letter-spacing: 1px; }
    </style>
</head>
<body>

    <div class="navbar">
        <div class="logo">CURA</div>
        <div style="font-size: 16px;">🔍</div>
    </div>

    <div class="categories">
        <div class="cat-pill active">Featured</div>
        <div class="cat-pill">Apparel</div>
        <div class="cat-pill">Eyewear</div>
        <div class="cat-pill">Lifestyle</div>
    </div>

    <div class="banner">
        <img src="https://images.unsplash.com/photo-1441986300917-64674bd600d8?w=800&auto=format&fit=crop&q=60" alt="Banner">
        <div class="banner-text">CURATED COLLECTION</div>
    </div>

    <div class="product-grid" id="deals-container"></div>

    <div class="bottom-nav">
        <div class="nav-item">HOME</div>
        <div class="nav-item">TRENDING</div>
        <div class="nav-item">COLLECTION</div>
        <div class="nav-item">ACCOUNT</div>
    </div>

    <script>
        const deals = [
            { brand: "Premium", name: "Oversized Cotton Tee", image: "https://images.unsplash.com/photo-1583743814966-8936f5b7be1a?w=500&q=60", newPrice: "₹899", oldPrice: "₹1999", discount: "55% OFF" },
            { brand: "Signature", name: "Classic Black Kurta", image: "https://images.unsplash.com/photo-1610113824422-540562e84d9f?w=500&q=60", newPrice: "₹1299", oldPrice: "₹2999", discount: "56% OFF" },
            { brand: "Essential", name: "Retro Square Frame", image: "https://images.unsplash.com/photo-1511499767150-a48a237f0083?w=500&q=60", newPrice: "₹1499", oldPrice: "₹3500", discount: "57% OFF" },
            { brand: "Audio", name: "Premium Wireless", image: "https://images.unsplash.com/photo-1590658268037-6bf12165a8df?w=500&q=60", newPrice: "₹1999", oldPrice: "₹5999", discount: "66% OFF" }
        ];

        const container = document.getElementById('deals-container');
        deals.forEach(deal => {
            container.innerHTML += `
                <div class="product-card">
                    <div class="discount-badge">${deal.discount}</div>
                    <img src="${deal.image}" alt="${deal.name}">
                    <div class="product-details">
                        <div class="brand">${deal.brand}</div>
                        <div class="title">${deal.name}</div>
                        <div class="price-row">
                            <span class="new-price">${deal.newPrice}</span>
                            <span class="old-price">${deal.oldPrice}</span>
                        </div>
                    </div>
                    <a href="#" class="buy-btn">View Deal</a>
                </div>
            `;
        });
    </script>
</body>
</html>
l
