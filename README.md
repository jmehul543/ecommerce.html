# ecommerce.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Simple E-Commerce Product Page</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    /* --------- GLOBAL STYLES --------- */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
        sans-serif;
      background: #f4f5fb;
      color: #222;
      line-height: 1.5;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    button {
      cursor: pointer;
      border: none;
    }

    /* --------- LAYOUT --------- */
    .page {
      max-width: 1200px;
      margin: 0 auto;
      padding: 1.5rem;
    }

    header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      margin-bottom: 1.5rem;
    }

    .logo {
      font-weight: 700;
      font-size: 1.4rem;
      letter-spacing: 0.05em;
    }

    .logo span {
      font-weight: 900;
    }

    .search-filters {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
      align-items: center;
    }

    .search-filters input,
    .search-filters select {
      padding: 0.4rem 0.6rem;
      border-radius: 4px;
      border: 1px solid #ccc;
      font-size: 0.9rem;
    }

    .search-box {
      min-width: 200px;
    }

    .layout {
      display: grid;
      grid-template-columns: minmax(0, 2.3fr) minmax(260px, 1fr);
      gap: 1.5rem;
    }

    /* --------- PRODUCTS GRID --------- */
    .products-section {
      background: #ffffff;
      padding: 1rem;
      border-radius: 10px;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.08);
    }

    .section-title {
      font-size: 1.1rem;
      font-weight: 600;
      margin-bottom: 0.75rem;
    }

    .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(170px, 1fr));
      gap: 1rem;
    }

    .product-card {
      background: #f9fafb;
      border-radius: 10px;
      padding: 0.75rem;
      display: flex;
      flex-direction: column;
      gap: 0.25rem;
      border: 1px solid #e5e7eb;
      transition: transform 0.15s ease, box-shadow 0.15s ease,
        border-color 0.15s ease;
    }

    .product-card:hover {
      transform: translateY(-2px);
      border-color: #c4b5fd;
      box-shadow: 0 4px 12px rgba(15, 23, 42, 0.12);
    }

    .product-image {
      width: 100%;
      height: 140px;
      border-radius: 8px;
      background: linear-gradient(145deg, #e0e7ff, #f5f3ff);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2rem;
    }

    .product-name {
      font-weight: 600;
      margin-top: 0.3rem;
      font-size: 0.95rem;
    }

    .product-category {
      font-size: 0.78rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      opacity: 0.7;
    }

    .product-price {
      font-weight: 700;
      margin-top: 0.25rem;
      font-size: 0.95rem;
    }

    .product-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-top: 0.4rem;
      gap: 0.5rem;
    }

    .stock-pill {
      font-size: 0.7rem;
      padding: 0.15rem 0.5rem;
      border-radius: 999px;
      background: #ecfdf3;
      border: 1px solid #bbf7d0;
      color: #166534;
    }

    .btn-primary {
      padding: 0.35rem 0.7rem;
      border-radius: 999px;
      background: #4f46e5;
      color: white;
      font-size: 0.8rem;
      font-weight: 600;
      transition: background 0.15s ease, transform 0.1s ease;
      white-space: nowrap;
    }

    .btn-primary:hover {
      background: #4338ca;
      transform: translateY(-1px);
    }

    .btn-primary:active {
      transform: translateY(0);
    }

    /* --------- CART SECTION --------- */
    .cart-section {
      background: #0f172a;
      color: #e5e7eb;
      padding: 1rem;
      border-radius: 12px;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.2);
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
    }

    .cart-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .cart-title {
      font-size: 1rem;
      font-weight: 600;
    }

    .cart-badge {
      font-size: 0.8rem;
      padding: 0.15rem 0.7rem;
      border-radius: 999px;
      background: #111827;
      border: 1px solid #4b5563;
    }

    .cart-items {
      max-height: 260px;
      overflow-y: auto;
      padding-right: 0.25rem;
    }

    .cart-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0.35rem 0;
      border-bottom: 1px solid rgba(148, 163, 184, 0.3);
      font-size: 0.85rem;
      gap: 0.5rem;
    }

    .cart-item:last-child {
      border-bottom: none;
    }

    .cart-item-info {
      display: flex;
      flex-direction: column;
    }

    .cart-item-name {
      font-weight: 500;
    }

    .cart-item-meta {
      font-size: 0.75rem;
      opacity: 0.8;
    }

    .cart-item-actions {
      text-align: right;
    }

    .cart-item-price {
      font-weight: 600;
    }

    .btn-link {
      background: transparent;
      color: #f97373;
      font-size: 0.75rem;
      margin-top: 0.1rem;
      text-decoration: underline;
    }

    .cart-footer {
      border-top: 1px solid rgba(148, 163, 184, 0.35);
      padding-top: 0.6rem;
      display: flex;
      flex-direction: column;
      gap: 0.4rem;
    }

    .cart-total {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
    }

    .cart-total-label {
      font-size: 0.85rem;
      opacity: 0.8;
    }

    .cart-total-amount {
      font-weight: 700;
      font-size: 1rem;
    }

    .btn-secondary {
      width: 100%;
      padding: 0.5rem 0.7rem;
      border-radius: 999px;
      background: #e5e7eb;
      color: #111827;
      font-size: 0.85rem;
      font-weight: 600;
      margin-top: 0.2rem;
      transition: background 0.15s ease;
    }

    .btn-secondary:hover {
      background: #d1d5db;
    }

    .cart-empty {
      font-size: 0.8rem;
      opacity: 0.8;
      font-style: italic;
    }

    /* --------- FILTER STRIP --------- */
    .filter-strip {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      margin-bottom: 0.75rem;
      font-size: 0.85rem;
    }

    .filter-group {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      align-items: center;
    }

    .filter-group label {
      font-size: 0.8rem;
      opacity: 0.8;
    }

    .price-input {
      width: 80px;
    }

    .pill {
      padding: 0.15rem 0.6rem;
      border-radius: 999px;
      background: #eef2ff;
      font-size: 0.75rem;
      color: #4338ca;
    }

    /* --------- RESPONSIVE --------- */
    @media (max-width: 800px) {
      .layout {
        grid-template-columns: 1fr;
      }

      .cart-section {
        order: -1;
      }
    }
  </style>
</head>
<body>
  <div class="page">
    <!-- HEADER -->
    <header>
      <div class="logo">
        <span>Shop</span>Lite
      </div>
      <div class="search-filters">
        <input
          type="text"
          id="searchInput"
          class="search-box"
          placeholder="Search products..."
        />
        <select id="categoryFilter">
          <option value="all">All Categories</option>
          <option value="Clothing">Clothing</option>
          <option value="Electronics">Electronics</option>
          <option value="Accessories">Accessories</option>
        </select>
      </div>
    </header>

    <!-- MAIN LAYOUT -->
    <main class="layout">
      <!-- PRODUCTS -->
      <section class="products-section">
        <div class="filter-strip">
          <div class="filter-group">
            <label>Price:</label>
            <input
              type="number"
              id="minPrice"
              class="price-input"
              placeholder="Min"
              min="0"
            />
            <span>-</span>
            <input
              type="number"
              id="maxPrice"
              class="price-input"
              placeholder="Max"
              min="0"
            />
            <button class="btn-primary" id="applyFiltersBtn">Apply</button>
          </div>
          <div class="pill">
            <span id="productCount">0</span> products
          </div>
        </div>
        <div id="productsGrid" class="products-grid"></div>
      </section>

      <!-- CART -->
      <aside class="cart-section">
        <div class="cart-header">
          <div class="cart-title">Your Cart</div>
          <div class="cart-badge">
            <span id="cartCount">0</span> items
          </div>
        </div>
        <div id="cartItems" class="cart-items">
          <p class="cart-empty">Your cart is empty. Start shopping!</p>
        </div>
        <div class="cart-footer">
          <div class="cart-total">
            <span class="cart-total-label">Total:</span>
            <span id="cartTotal" class="cart-total-amount">₹0</span>
          </div>
          <button class="btn-secondary" id="clearCartBtn">
            Clear Cart
          </button>
        </div>
      </aside>
    </main>
  </div>

  <script>
    // ------------------ DATA ------------------
    const products = [
      {
        id: 1,
        name: "Classic White T-Shirt",
        category: "Clothing",
        price: 499,
        emoji: "👕"
      },
      {
        id: 2,
        name: "Casual Denim Jeans",
        category: "Clothing",
        price: 1299,
        emoji: "👖"
      },
      {
        id: 3,
        name: "Wireless Earbuds",
        category: "Electronics",
        price: 1999,
        emoji: "🎧"
      },
      {
        id: 4,
        name: "Smartphone Stand",
        category: "Accessories",
        price: 299,
        emoji: "📱"
      },
      {
        id: 5,
        name: "Analog Wrist Watch",
        category: "Accessories",
        price: 899,
        emoji: "⌚"
      },
      {
        id: 6,
        name: "Bluetooth Speaker",
        category: "Electronics",
        price: 1499,
        emoji: "🔊"
      },
      {
        id: 7,
        name: "Sports Running Shoes",
        category: "Clothing",
        price: 1599,
        emoji: "👟"
      },
      {
        id: 8,
        name: "Laptop Sleeve",
        category: "Accessories",
        price: 649,
        emoji: "💻"
      }
    ];

    let filteredProducts = [...products];
    const cart = [];

    // ------------------ DOM ELEMENTS ------------------
    const productsGrid = document.getElementById("productsGrid");
    const searchInput = document.getElementById("searchInput");
    const categoryFilter = document.getElementById("categoryFilter");
    const minPriceInput = document.getElementById("minPrice");
    const maxPriceInput = document.getElementById("maxPrice");
    const applyFiltersBtn = document.getElementById("applyFiltersBtn");
    const productCountSpan = document.getElementById("productCount");

    const cartItemsContainer = document.getElementById("cartItems");
    const cartCountSpan = document.getElementById("cartCount");
    const cartTotalSpan = document.getElementById("cartTotal");
    const clearCartBtn = document.getElementById("clearCartBtn");

    // ------------------ RENDER PRODUCTS ------------------
    function renderProducts() {
      productsGrid.innerHTML = "";
      productCountSpan.textContent = filteredProducts.length;

      if (filteredProducts.length === 0) {
        productsGrid.innerHTML =
          "<p>No products found. Try adjusting your filters.</p>";
        return;
      }

      filteredProducts.forEach((product) => {
        const card = document.createElement("div");
        card.className = "product-card";

        card.innerHTML = `
          <div class="product-image">${product.emoji}</div>
          <div class="product-category">${product.category}</div>
          <div class="product-name">${product.name}</div>
          <div class="product-price">₹${product.price}</div>
          <div class="product-footer">
            <span class="stock-pill">In stock</span>
            <button class="btn-primary" data-id="${product.id}">
              Add to Cart
            </button>
          </div>
        `;

        productsGrid.appendChild(card);
      });

      // Attach event listeners to "Add to Cart" buttons
      const addButtons = productsGrid.querySelectorAll("button[data-id]");
      addButtons.forEach((btn) => {
        btn.addEventListener("click", () => {
          const id = parseInt(btn.getAttribute("data-id"), 10);
          addToCart(id);
        });
      });
    }

    // ------------------ FILTER LOGIC ------------------
    function applyFilters() {
      const searchTerm = searchInput.value.trim().toLowerCase();
      const category = categoryFilter.value;
      const minPrice = parseFloat(minPriceInput.value);
      const maxPrice = parseFloat(maxPriceInput.value);

      filteredProducts = products.filter((product) => {
        // Search filter
        const matchesSearch =
          product.name.toLowerCase().includes(searchTerm) ||
          product.category.toLowerCase().includes(searchTerm);

        // Category filter
        const matchesCategory =
          category === "all" || product.category === category;

        // Price filter
        let matchesPrice = true;
        if (!isNaN(minPrice) && product.price < minPrice) {
          matchesPrice = false;
        }
        if (!isNaN(maxPrice) && product.price > maxPrice) {
          matchesPrice = false;
        }

        return matchesSearch && matchesCategory && matchesPrice;
      });

      renderProducts();
    }

    // ------------------ CART LOGIC ------------------
    function addToCart(productId) {
      const existing = cart.find((item) => item.id === productId);
      if (existing) {
        existing.quantity += 1;
      } else {
        const product = products.find((p) => p.id === productId);
        cart.push({
          ...product,
          quantity: 1
        });
      }
      renderCart();
    }

    function removeFromCart(productId) {
      const index = cart.findIndex((item) => item.id === productId);
      if (index !== -1) {
        cart.splice(index, 1);
        renderCart();
      }
    }

    function clearCart() {
      cart.length = 0;
      renderCart();
    }

    function renderCart() {
      cartItemsContainer.innerHTML = "";

      if (cart.length === 0) {
        cartItemsContainer.innerHTML =
          '<p class="cart-empty">Your cart is empty. Start shopping!</p>';
      } else {
        cart.forEach((item) => {
          const row = document.createElement("div");
          row.className = "cart-item";

          row.innerHTML = `
            <div class="cart-item-info">
              <span class="cart-item-name">${item.name}</span>
              <span class="cart-item-meta">Qty: ${
                item.quantity
              } · ₹${item.price} each</span>
            </div>
            <div class="cart-item-actions">
              <div class="cart-item-price">₹${
                item.price * item.quantity
              }</div>
              <button class="btn-link" data-id="${item.id}">
                Remove
              </button>
            </div>
          `;

          cartItemsContainer.appendChild(row);
        });

        const removeButtons =
          cartItemsContainer.querySelectorAll("button[data-id]");
        removeButtons.forEach((btn) => {
          btn.addEventListener("click", () => {
            const id = parseInt(btn.getAttribute("data-id"), 10);
            removeFromCart(id);
          });
        });
      }

      // Update cart stats
      const totalItems = cart.reduce(
        (sum, item) => sum + item.quantity,
        0
      );
      const totalAmount = cart.reduce(
        (sum, item) => sum + item.price * item.quantity,
        0
      );

      cartCountSpan.textContent = totalItems;
      cartTotalSpan.textContent = "₹" + totalAmount;
    }

    // ------------------ EVENT LISTENERS ------------------
    searchInput.addEventListener("input", applyFilters);
    categoryFilter.addEventListener("change", applyFilters);
    applyFiltersBtn.addEventListener("click", applyFilters);
    clearCartBtn.addEventListener("click", clearCart);

    // Initial render
    applyFilters();
  </script>
</body>
</html>

