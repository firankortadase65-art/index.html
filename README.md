# index.html
<!DOCTYPE html>
<html lang="am">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Fira Online Store</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#f6f7f9;color:#222}
header{background:#111827;color:#fff;padding:18px;text-align:center}
header h1{font-size:24px}
header p{font-size:14px;opacity:.8;margin-top:4px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px;padding:16px;max-width:1000px;margin:auto}
.card{background:#fff;border-radius:12px;overflow:hidden;box-shadow:0 2px 8px rgba(0,0,0,.08)}
.card img{width:100%;height:220px;object-fit:cover;background:#e5e7eb}
.card .info{padding:14px}
.card h3{font-size:17px;margin-bottom:6px}
.card p{font-size:14px;color:#555;margin-bottom:8px}
.price{font-weight:bold;font-size:18px;color:#059669;margin-bottom:10px}
button{width:100%;padding:12px;border:0;border-radius:8px;background:#059669;color:#fff;font-size:15px;cursor:pointer}
#pay{display:none;max-width:500px;margin:16px auto;background:#fff;padding:18px;border-radius:12px;box-shadow:0 2px 8px rgba(0,0,0,.08)}
#pay h2{margin-bottom:10px}
#pay .row{padding:10px;border-bottom:1px solid #eee;font-size:15px}
footer{text-align:center;padding:20px;font-size:13px;color:#777}
</style>
</head>
<body>
<header>
<h1>Fira Online Store</h1>
<p>ጥራት ያላቸው ምርቶች በቀላሉ በኦንላይን</p>
</header>

<div class="grid">

<div class="card">
<img src="watch.jpg" alt="HainoTeko GT5 Pro ስማርት ሰዓት">
<div class="info">
<h3>HainoTeko GT5 Pro ስማርት ሰዓት</h3>
<p>AMOLED ስክሪን፣ ሦስት ጥንድ ማሰሪያዎች</p>
<div class="price">7,000 ብር</div>
<button onclick="order('HainoTeko GT5 Pro ስማርት ሰዓት',7000)">አሁን ግዛ</button>
</div>
</div>

<div class="card">
<img src="mic.jpg" alt="Jmary MW-19 ዋይርለስ ማይክ">
<div class="info">
<h3>Jmary MW-19 ዋይርለስ ማይክ</h3>
<p>ድምጽ ቆራጭ፣ ቻርጂንግ ኬዝ ያለው</p>
<div class="price">4,500 ብር</div>
<button onclick="order('Jmary MW-19 ዋይርለስ ማይክ',4500)">አሁን ግዛ</button>
</div>
</div>

<div class="card">
<img src="hellokitty.jpg" alt="ሃሎ ኪቲ ስልክ ከቨር">
<div class="info">
<h3>ሃሎ ኪቲ ስልክ ከቨር</h3>
<p>በሮዝ፣ በቡናማና በጥቁር ቀለም</p>
<div class="price">2,000 ብር</div>
<button onclick="order('ሃሎ ኪቲ ስልክ ከቨር',2000)">አሁን ግዛ</button>
</div>
</div>

<div class="card">
<img src="s24ultra.jpg" alt="S24 Ultra ከቨር">
<div class="info">
<h3>S24 Ultra ከቨር</h3>
<p>360 ዲግሪ የሚሽከረከር ስታንድ ያለው</p>
<div class="price">4,000 ብር</div>
<button onclick="order('S24 Ultra ከቨር',4000)">አሁን ግዛ</button>
</div>
</div>

<div class="card">
<img src="powerbank.jpg" alt="ዋይርለስ ፓወር ባንክ">
<div class="info">
<h3>ዋይርለስ ፓወር ባንክ</h3>
<p>ያለ ገመድ የሚሞላ</p>
<div class="price">6,000 ብር</div>
<button onclick="order('ዋይርለስ ፓወር ባንክ',6000)">አሁን ግዛ</button>
</div>
</div>

</div>

<div id="pay">
<h2>የክፍያ መመሪያ</h2>
<p id="item" style="margin-bottom:10px;font-weight:bold"></p>
<div class="row">ቴሌብር፡ 0969794982 (ስም፦ ፍራንኮ ታደሰ)</div>
<div class="row">የኢትዮጵያ ንግድ ባንክ፡ 1077718293 (ስም፦ ፍራንኮ ታደሰ)</div>
<div class="row">ከከፈሉ በኋላ የክፍያውን ስክሪንሹት ይላኩልን።</div>
</div>

<footer>© Fira Online Store</footer>

<script>
function order(name,price){
  var p=document.getElementById('pay');
  document.getElementById('item').textContent=name+' - '+price.toLocaleString()+' ብር';
  p.style.display='block';
  p.scrollIntoView({behavior:'smooth'});
}
</script>
</body>
</html>
