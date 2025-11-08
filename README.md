<!DOCTYPE html>
<html>
<head>
  <title>MyShop - E-Commerce Portal</title>
  <style>
    body { font-family: Arial; margin: 0; background: #f5f5f5; }

    header { background: #222; color: #fff; padding: 15px; }
    nav a { color: #fff; margin-right: 15px; cursor: pointer; text-decoration: none; }

    section { display: none; padding: 25px; }
    .active { display: block; }

    .container { max-width: 700px; margin: auto; background: white; padding: 20px; border-radius: 6px; }

    input, button { width: 100%; padding: 10px; margin: 8px 0; }
    button { background: #333; color: white; cursor: pointer; border: none; }
    button:hover { background: #444; }

    .product-box { display: flex; gap: 20px; margin-top: 20px; }
    .product { background: #fff; padding: 15px; border-radius: 5px; width: 200px; }
  </style>
</head>
<body>

<header>
  <h2>MyShop</h2>
  <nav>
    <a onclick="showSection('home')">Home</a>
    <a onclick="showSection('register')">Register</a>
    <a onclick="showSection('login')">Login</a>
    <a onclick="showSection('products')">Products</a>
    <a onclick="showSection('wishlist')">Wishlist</a>
    <a onclick="showSection('orders')">Orders</a>
  </nav>
</header>

<!-- HOME -->
<section id="home" class="active">
  <div class="container">
    <h1>Welcome to MyShop</h1>
    <p>Simple E-Commerce Portal using HTML + CSS + JavaScript</p>
  </div>
</section>

<!-- REGISTER -->
<section id="register">
  <div class="container">
    <h2>Register</h2>
    <form onsubmit="return registerUser()">
      <input id="r_name" placeholder="Full Name">
      <input id="r_email" placeholder="Email">
      <input id="r_pass" type="password" placeholder="Password">
      <button type="submit">Register</button>
    </form>
  </div>
</section>

<!-- LOGIN -->
<section id="login">
  <div class="container">
    <h2>Login</h2>
    <form onsubmit="return loginUser()">
      <input id="l_email" placeholder="Email">
      <input id="l_pass" type="password" placeholder="Password">
      <button type="submit">Login</button>
    </form>
  </div>
</section>

<!-- PRODUCTS -->
<section id="products">
  <div class="container">
    <h2>Products</h2>
    <div class="product-box">
      <div class="product">
        <h3>Headphones</h3>
        <p>₹ 2999</p>
        <button onclick="addToWishlist('Headphones')">Wishlist</button>
        <button onclick="placeOrder('Headphones')">Order</button>
      </div>

      <div class="product">
        <h3>Smartphone</h3>
        <p>₹ 14999</p>
        <button onclick="addToWishlist('Smartphone')">Wishlist</button>
        <button onclick="placeOrder('Smartphone')">Order</button>
      </div>
    </div>
  </div>
</section>

<!-- WISHLIST -->
<section id="wishlist">
  <div class="container">
    <h2>Your Wishlist</h2>
    <ul id="wishlistItems"></ul>
  </div>
</section>

<!-- ORDERS -->
<section id="orders">
  <div class="container">
    <h2>Your Orders</h2>
    <ul id="orderItems"></ul>
  </div>
</section>

<script>
  function showSection(id) {
    document.querySelectorAll("section").forEach(s => s.classList.remove("active"));
    document.getElementById(id).classList.add("active");
  }

  function registerUser() {
    let name = r_name.value.trim();
    let email = r_email.value.trim();
    let pass = r_pass.value;

    if (name.length < 3) return alert("Name must be at least 3 letters");
    if (!email.includes("@")) return alert("Invalid email");
    if (pass.length < 6) return alert("Password must be at least 6 characters");

    localStorage.setItem("user", JSON.stringify({name, email, pass}));
    alert("Registration successful!");
    showSection("login");
    return false;
  }

  function loginUser() {
    let email = l_email.value;
    let pass = l_pass.value;
    let user = JSON.parse(localStorage.getItem("user"));

    if (!user || user.email !== email || user.pass !== pass)
      return alert("Incorrect Email or Password");

    alert("Login Successful!");
    showSection("products");
    return false;
  }

  function addToWishlist(item) {
    let list = JSON.parse(localStorage.getItem("wishlist") || "[]");
    if (!list.includes(item)) list.push(item);
    localStorage.setItem("wishlist", JSON.stringify(list));
    loadWishlist();
    alert("Added to Wishlist");
  }

  function loadWishlist() {
    let list = JSON.parse(localStorage.getItem("wishlist") || "[]");
    wishlistItems.innerHTML = list.map(i => `<li>${i}</li>`).join("");
  }

  function placeOrder(item) {
    let orders = JSON.parse(localStorage.getItem("orders") || "[]");
    orders.push(item + " - " + new Date().toLocaleString());
    localStorage.setItem("orders", JSON.stringify(orders));
    loadOrders();
    alert("Order Placed");
  }

  function loadOrders() {
    let orders = JSON.parse(localStorage.getItem("orders") || "[]");
    orderItems.innerHTML = orders.map(i => `<li>${i}</li>`).join("");
  }

  loadWishlist();
  loadOrders();
</script>

</body>
</html>
