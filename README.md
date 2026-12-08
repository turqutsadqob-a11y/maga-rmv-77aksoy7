
<!DOCTYPE html>
<html lang="az">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>UC VIP Store</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background: #0d101b;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  background: #111522;
  padding: 18px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #292e40;
}

.logo {
  font-size: 23px;
  font-weight: bold;
  color: #f6c744;
}

nav a {
  color: #ddd;
  text-decoration: none;
  margin-left: 14px;
  font-size: 13px;
}

.hero {
  padding: 45px 20px;
  text-align: center;
  background: linear-gradient(120deg,#17233e,#10121c,#382a16);
}

.hero h1 {
  font-size: 35px;
  color: #f5c542;
  margin-bottom: 12px;
}

.hero p {
  color: #c2c6d4;
}

.container {
  max-width: 1100px;
  margin: auto;
  padding: 20px;
}

.notice {
  background: #272317;
  border: 1px solid #80652a;
  color: #f5d67a;
  padding: 12px;
  border-radius: 9px;
  font-size: 13px;
  margin-bottom: 20px;
}

h2 {
  margin: 15px 0;
}

.layout {
  display: grid;
  grid-template-columns: 1.7fr 1fr;
  gap: 20px;
}

.products {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 12px;
}

.product {
  background: #191e2d;
  border: 1px solid #343b50;
  border-radius: 12px;
  padding: 18px 8px;
  text-align: center;
  cursor: pointer;
  transition: .2s;
}

.product:hover,
.product.active {
  border: 2px solid #f5c542;
  background: #292638;
}

.uc {
  color: #f5c542;
  font-size: 23px;
  font-weight: bold;
}

.product p {
  margin-top: 9px;
  color: #c4c7d2;
  font-size: 13px;
}

.panel {
  background: #191e2d;
  border: 1px solid #343b50;
  border-radius: 12px;
  padding: 20px;
}

input {
  width: 100%;
  padding: 14px;
  margin: 12px 0;
  border-radius: 8px;
  border: 1px solid #41485c;
  background: #101522;
  color: white;
  font-size: 15px;
}

button {
  border: none;
  padding: 14px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
  width: 100%;
}

.pay {
  background: #f5c542;
  color: #171717;
  margin-top: 20px;
  font-size: 16px;
}

.telegram {
  display: block;
  text-align: center;
  padding: 15px;
  background: #1879ce;
  color: white;
  text-decoration: none;
  border-radius: 9px;
  margin-top: 15px;
  font-weight: bold;
}

.summary {
  margin-top: 20px;
  line-height: 2.3;
  color: #c9ccda;
}

.summary strong {
  color: #f5c542;
  float: right;
}

footer {
  text-align: center;
  padding: 28px;
  color: #9299aa;
  border-top: 1px solid #292e40;
  margin-top: 30px;
  font-size: 13px;
}

#result {
  display: none;
  background: #172a22;
  border: 1px solid #329b65;
  border-radius: 12px;
  padding: 20px;
  margin-top: 20px;
  text-align: center;
}

@media(max-width:700px) {
  .layout {
    grid-template-columns: 1fr;
  }
  .products {
    grid-template-columns: repeat(2,1fr);
  }
  nav a {
    margin-left: 6px;
    font-size: 11px;
  }
  .hero h1 {
    font-size: 27px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">★ UC VIP STORE</div>
  <nav>
    <a href="#">Ana səhifə</a>
    <a href="#uc">UC Yüklə</a>
    <a href="#support">Dəstək</a>
  </nav>
</header>

<section class="hero">
  <h1>PUBG MOBILE UC</h1>
  <p>UC paketlərini seç və sifarişini yarat!</p>
</section>

<div class="container">

<div class="notice">
  DEMO MAĞAZA — Bu səhifədə real ödəniş aparılmır və UC göndərilmir.
</div>

<div class="layout">

<section id="uc">
  <h2>🎁 UC Paketlərini Seç</h2>

  <div class="products" id="products"></div>
</section>

<aside class="panel">

<h2>👤 Oyun ID-ni daxil et</h2>

<input
  type="text"
  id="playerID"
  placeholder="PUBG Mobile Player ID"
  maxlength="30"
>

<div class="summary">
  <div>Seçilən paket: <strong id="selectedUC">60 UC</strong></div>
  <div>Nümunə qiymət: <strong id="price">1.99 ₼</strong></div>
  <div>Sifariş növü: <strong>DEMO</strong></div>
</div>

<button class="pay" onclick="makeOrder()">
  SİFARİŞ YARAT
</button>

<div id="result">
  <h2 style="color:#65db91">✓ Demo sifariş yaradıldı</h2>
  <p id="orderText" style="margin-top:12px"></p>
  <p style="margin-top:12px;color:#f5d67a">
    Bu sifariş ödənilməyib. UC göndərilməyəcək.
  </p>
</div>

<a class="telegram"
href="https://t.me/delletaccount"
target="_blank">
KURUCUYA ULAŞ — TELEGRAM
</a>

</aside>
</div>

</div>

<footer id="support">
  <h3 style="color:#f5c542">UC VIP STORE</h3>
  <p style="margin-top:10px">
    Telegram: @delletaccount
  </p>
  <p style="margin-top:10px">
    Demo layihə. PUBG MOBILE ilə rəsmi əlaqəsi yoxdur.
  </p>
</footer>

<script>
const packages = [
  {uc:60, price:"1.99"},
  {uc:325, price:"9.99"},
  {uc:660, price:"19.99"},
  {uc:1800, price:"49.99"},
  {uc:3850, price:"99.99"},
  {uc:8100, price:"199.99"},
  {uc:16000, price:"399.99"},
  {uc:50000, price:"999.99"},
  {uc:100000, price:"1999.99"}
];

let selected = packages[0];

const products = document.getElementById("products");

packages.forEach((item,index) => {
  const card = document.createElement("div");
  card.className = "product" + (index === 0 ? " active" : "");

  card.innerHTML = `
    <div class="uc">💎</div>
    <h3>${item.uc.toLocaleString("en-US")} UC</h3>
    <p>${item.price} ₼</p>
  `;

  card.onclick = () => {
    selected = item;

    document.querySelectorAll(".product")
      .forEach(p => p.classList.remove("active"));

    card.classList.add("active");

    document.getElementById("selectedUC").textContent =
      item.uc.toLocaleString("en-US") + " UC";

    document.getElementById("price").textContent =
      item.price + " ₼";

    document.getElementById("result").style.display = "none";
  };

  products.appendChild(card);
});

function makeOrder() {
  const id = document.getElementById("playerID").value.trim();

  if (!/^[0-9]{5,30}$/.test(id)) {
    alert("Düzgün PUBG Player ID daxil et!");
    return;
  }

  document.getElementById("orderText").textContent =
    "Player ID: " + id +
    " | Paket: " + selected.uc + " UC";

  document.getElementById("result").style.display = "block";
}
</script>

</body>
</html>
