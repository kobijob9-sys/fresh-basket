
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fresh Basket | Fresh Fruits Nairobi</title>
<style>
:root {
  --green:#174c36;
  --light:#eaf1e7;
  --cream:#fafaf5;
  --orange:#e99b48;
  --text:#26352b;
}
*{box-sizing:border-box}
body{
  margin:0;
  font-family:Arial,sans-serif;
  background:var(--cream);
  color:var(--text);
}
header{
  background:white;
  padding:18px 7%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  position:sticky;
  top:0;
  z-index:5;
  box-shadow:0 2px 12px #0000000c;
}
.logo{
  font-size:25px;
  font-weight:bold;
  color:var(--green);
}
nav a{
  margin:0 12px;
  text-decoration:none;
  color:var(--green);
  font-weight:bold;
}
button{
  cursor:pointer;
  border:0;
  border-radius:8px;
  padding:12px 18px;
  font-weight:bold;
}
.cart-button,.buy{
  background:var(--green);
  color:white;
}
.hero{
  padding:75px 8%;
  background:var(--light);
  display:grid;
  grid-template-columns:1fr 1fr;
  align-items:center;
  gap:30px;
}
.hero h1{
  font-family:Georgia,serif;
  color:var(--green);
  font-size:clamp(42px,6vw,68px);
  margin:10px 0;
}
.hero p{
  line-height:1.8;
  color:#56675a;
}
.hero img{
  width:100%;
  height:380px;
  object-fit:cover;
  border-radius:25px;
}
.eyebrow{
  color:#9b713d;
  letter-spacing:3px;
  font-size:12px;
  font-weight:bold;
}
.section{
  padding:65px 7%;
}
.section h2{
  color:var(--green);
  font-family:Georgia,serif;
  font-size:36px;
}
.intro{
  color:#718074;
}
.filters{
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  margin:25px 0;
}
.filter{
  background:#e9eee5;
  color:var(--green);
}
.filter.active{
  background:var(--green);
  color:white;
}
.products{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:22px;
}
.product{
  background:white;
  border-radius:16px;
  overflow:hidden;
  box-shadow:0 5px 20px #0000000a;
}
.product img{
  width:100%;
  height:190px;
  object-fit:cover;
}
.product-info{
  padding:17px;
}
.product h3{
  color:var(--green);
  margin:5px 0;
}
.price{
  font-weight:bold;
  color:#bd7834;
  margin:12px 0;
}
.product button{
  width:100%;
}
.wholesale{
  background:var(--green);
  color:white;
  border-radius:20px;
  padding:40px;
}
.wholesale h2{color:white}
.wholesale p{line-height:1.8;color:#e4eee6}
.contact{
  background:var(--light);
  padding:40px 7%;
  line-height:1.8;
}
footer{
  background:#123a29;
  color:white;
  padding:30px;
  text-align:center;
}
.cart-panel{
  display:none;
  position:fixed;
  inset:0;
  background:#0008;
  z-index:10;
  justify-content:flex-end;
}
.cart-content{
  background:white;
  width:min(450px,100%);
  padding:25px;
  overflow:auto;
}
.cart-content input,.cart-content select{
  width:100%;
  padding:12px;
  margin:7px 0 14px;
  border:1px solid #ddd;
  border-radius:7px;
}
.cart-content label{
  font-size:13px;
  font-weight:bold;
}
.cart-line{
  display:flex;
  justify-content:space-between;
  gap:10px;
  padding:12px 0;
  border-bottom:1px solid #eee;
}
.cart-line button{
  padding:5px 9px;
  margin-left:4px;
}
.checkout{
  width:100%;
  background:var(--green);
  color:white;
  margin-top:15px;
}
.total{
  font-size:20px;
  font-weight:bold;
  color:var(--green);
  padding:20px 0;
}
@media(max-width:850px){
  .products{grid-template-columns:repeat(2,1fr)}
  .hero{grid-template-columns:1fr}
  .hero img{height:280px}
  nav{display:none}
}
@media(max-width:480px){
  .products{grid-template-columns:1fr 1fr;gap:10px}
  .product img{height:130px}
  .product-info{padding:10px}
  .product h3{font-size:14px}
  .product-info button{padding:10px 5px}
}
</style>
</head>

<body>

<header>
  <div class="logo">🍃 Fresh Basket</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#shop">Shop</a>
    <a href="#wholesale">Wholesale</a>
    <a href="#contact">Contact</a>
  </nav>
  <button class="cart-button" onclick="openCart()">
    Basket (<span id="count">0</span>)
  </button>
</header>

<section class="hero" id="home">
  <div>
    <div class="eyebrow">FRESHNESS YOU CAN TRUST</div>
    <h1>Nature's goodness, delivered.</h1>
    <p>
      Welcome to Fresh Basket. Discover fresh, quality fruits
      at affordable prices. Whether you're shopping for your
      home or buying in bulk, we've got you covered.
    </p>
    <a href="#shop">
      <button class="cart-button">Explore our fruits →</button>
    </a>
  </div>
  <img src="https://images.unsplash.com/photo-1619566636858-adf3ef46400b?w=1000"
       alt="Fresh colourful fruit selection">
</section>

<section class="section" id="shop">
  <div class="eyebrow">OUR COLLECTION</div>
  <h2>Fresh from the market.</h2>
  <p class="intro">Choose your favourites and add them to your basket.</p>

  <div class="filters">
    <button class="filter active" onclick="filterProducts('All',this)">All</button>
    <button class="filter" onclick="filterProducts('Tropical',this)">Tropical</button>
    <button class="filter" onclick="filterProducts('Citrus',this)">Citrus</button>
    <button class="filter" onclick="filterProducts('Everyday',this)">Everyday</button>
  </div>

  <div class="products" id="products"></div>
  <p class="intro">Prices displayed are sample prices. Confirm availability and update them before accepting orders.</p>
</section>

<section class="section" id="wholesale">
  <div class="wholesale">
    <div class="eyebrow" style="color:#d9edb7">BULK BUYING AVAILABLE</div>
    <h2>More fruits. Better convenience.</h2>
    <p>
      Are you a retailer, restaurant, school, office or event
      organiser? Fresh Basket welcomes wholesale enquiries.
      Select wholesale at checkout and tell us what quantities
      you require. We'll confirm your quotation.
    </p>
    <a href="#shop">
      <button style="background:white;color:#174c36">
        Start a bulk order →
      </button>
    </a>
  </div>
</section>

<section class="contact" id="contact">
  <div class="eyebrow">GET IN TOUCH</div>
  <h2>Let's get your basket ready.</h2>
  <p><b>Business:</b> Fresh Basket</p>
  <p><b>Location:</b> Nairobi, Kenya</p>
  <p><b>WhatsApp:</b> 0724681911</p>
  <p><b>Delivery:</b> Home delivery and customer collection</p>
  <p>Fresh fruits for homes, businesses and bulk buyers.</p>
</section>

<footer>
  <h3>🍃 Fresh Basket</h3>
  Freshness delivered, one basket at a time.
  <p>© <span id="year"></span> Fresh Basket Nairobi</p>
</footer>

<div class="cart-panel" id="cartPanel">
  <div class="cart-content">
    <button onclick="closeCart()" style="float:right">✕</button>
    <h2>Your Basket 🧺</h2>
    <div id="cartItems"></div>
    <div class="total" id="total">Total: KSh 0</div>

    <h3>Order details</h3>
    <label>Full name</label>
    <input id="customer" placeholder="Your name">

    <label>Phone number</label>
    <input id="phone" placeholder="07XX XXX XXX">

    <label>Order type</label>
    <select id="orderType">
      <option>Retail</option>
      <option>Wholesale</option>
    </select>

    <label>Fulfilment method</label>
    <select id="delivery">
      <option>Home delivery</option>
      <option>Customer collection</option>
    </select>

    <label>Delivery location / collection point</label>
    <input id="location" placeholder="Estate or collection location">

    <label>Additional instructions</label>
    <input id="notes" placeholder="Optional">

    <button class="checkout" onclick="sendOrder()">
      Order through WhatsApp →
    </button>
    <p class="intro">
      WhatsApp will open with your order details ready to send.
      Delivery charges and payment will be confirmed separately.
    </p>
  </div>
</div>

<script>
const WHATSAPP = "254724681911";

const fruits = [
 {id:1,name:"Mangoes",price:80,unit:"piece",cat:"Tropical",
  img:"https://images.unsplash.com/photo-1553279768-865429fa0078?w=600"},
 {id:2,name:"Oranges",price:180,unit:"kg",cat:"Citrus",
  img:"https://images.unsplash.com/photo-1547514701-42782101795e?w=600"},
 {id:3,name:"Bananas",price:120,unit:"kg",cat:"Everyday",
  img:"https://images.unsplash.com/photo-1571771894821-ce9b6c11b08e?w=600"},
 {id:4,name:"Apples",price:350,unit:"kg",cat:"Everyday",
  img:"https://images.unsplash.com/photo-1560806887-1e4cd0b6cbd6?w=600"},
 {id:5,name:"Pineapple",price:150,unit:"piece",cat:"Tropical",
  img:"https://images.unsplash.com/photo-1550258987-190a2d41a8ba?w=600"},
 {id:6,name:"Avocados",price:50,unit:"piece",cat:"Everyday",
  img:"https://images.unsplash.com/photo-1523049673857-eb18f1d7b578?w=600"},
 {id:7,name:"Watermelon",price:250,unit:"piece",cat:"Tropical",
  img:"https://images.unsplash.com/photo-1563114773-84221bd62daa?w=600"},
 {id:8,name:"Grapes",price:300,unit:"punnet",cat:"Everyday",
  img:"https://images.unsplash.com/photo-1537640538966-79f369143f8f?w=600"}
];

let basket = {};

function money(n){
 return "KSh " + n.toLocaleString("en-KE");
}

function showProducts(category="All"){
 const selected=fruits.filter(f=>category==="All"||f.cat===category);
 document.getElementById("products").innerHTML=selected.map(f=>`
 <div class="product">
  <img src="${f.img}" alt="${f.name}" loading="lazy">
  <div class="product-info">
   <small>${f.cat}</small>
   <h3>${f.name}</h3>
   <div class="price">${money(f.price)} / ${f.unit}</div>
   <button class="buy" onclick="add(${f.id})">Add to basket +</button>
  </div>
 </div>`).join("");
}

function filterProducts(category,button){
 document.querySelectorAll(".filter").forEach(b=>b.classList.remove("active"));
 button.classList.add("active");
 showProducts(category);
}

function add(id){
 basket[id]=(basket[id]||0)+1;
 updateCart();
}

function change(id,amount){
 basket[id]=(basket[id]||0)+amount;
 if(basket[id]<=0) delete basket[id];
 updateCart();
}

function updateCart(){
 let total=0,count=0;
 const entries=Object.entries(basket);
 document.getElementById("cartItems").innerHTML=entries.length?
 entries.map(([id,q])=>{
  const f=fruits.find(x=>x.id==id);
  total+=f.price*q;
  count+=q;
  return `<div class="cart-line">
   <div><b>${f.name}</b><br>${money(f.price*q)}</div>
   <div>
    <button onclick="change(${id},-1)">−</button>
    ${q}
    <button onclick="change(${id},1)">+</button>
   </div>
  </div>`;
 }).join(""):"Your basket is empty.";
 document.getElementById("count").textContent=count;
 document.getElementById("total").textContent="Total: "+money(total);
}

function openCart(){
 document.getElementById("cartPanel").style.display="flex";
 updateCart();
}

function closeCart(){
 document.getElementById("cartPanel").style.display="none";
}

function sendOrder(){
 const name=document.getElementById("customer").value.trim();
 const phone=document.getElementById("phone").value.trim();
 const location=document.getElementById("location").value.trim();

 if(!name||!phone||!location){
  alert("Please complete your name, phone and location.");
  return;
 }
 if(!Object.keys(basket).length){
  alert("Your basket is empty.");
  return;
 }

 const type=document.getElementById("orderType").value;
 const delivery=document.getElementById("delivery").value;
 const notes=document.getElementById("notes").value;
 let total=0;

 const items=Object.entries(basket).map(([id,q])=>{
  const f=fruits.find(x=>x.id==id);
  total+=f.price*q;
  return `- ${f.name}: ${q} ${f.unit} = ${money(f.price*q)}`;
 });

 const message=
 `Hello Fresh Basket! I would like to place an order.

Customer: ${name}
Phone: ${phone}
Order type: ${type}
Fulfilment: ${delivery}
Location: ${location}

ORDER:
${items.join("\n")}

Estimated total: ${money(total)}
Additional instructions: ${notes||"None"}

Please confirm availability, delivery charges and payment details.`;

 window.open(
  "https://wa.me/"+WHATSAPP+"?text="+encodeURIComponent(message),
  "_blank"
 );
}

document.getElementById("year").textContent=new Date().getFullYear();
showProducts();
updateCart();
</script>
</body>
</html>

