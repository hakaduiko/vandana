# vandana<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vandana Fabrication - ULTRA PRO</title>
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://checkout.razorpay.com/v1/checkout.js"></script>
<style>
.whatsapp{position:fixed;bottom:20px;right:20px;background:#25D366;color:white;padding:15px;border-radius:50%}
.product img{height:150px;width:100%;object-fit:cover}
</style>
</head>
<body class="bg-gray-100">

<header class="bg-black text-white text-center p-5 text-2xl font-bold">Vandana Fabrication (Satna)</header>

<!-- ADMIN LOGIN -->
<div id="login" class="text-center p-5">
<input id="u" placeholder="Username" class="p-2">
<input id="p" type="password" placeholder="Password" class="p-2">
<button onclick="login()" class="bg-black text-white px-3 py-1">Login</button>
</div>

<!-- ADD PRODUCT -->
<section class="p-5 text-center">
<h2>Add Product</h2>
<input id="name" placeholder="Item Name"><br>
<input id="price" placeholder="Price"><br>
<textarea id="desc" placeholder="Description"></textarea><br>
<input type="file" id="img"><br>
<button onclick="addProduct()" class="bg-black text-white px-3 py-1">Add</button>
</section>

<!-- PRODUCTS -->
<section class="p-5">
<div id="products" class="grid md:grid-cols-3 gap-3"></div>
</section>

<!-- AI CHAT -->
<section class="text-center p-5 bg-gray-200">
<input id="chat" placeholder="Ask AI..." class="p-2">
<button onclick="askAI()">Send</button>
<p id="res"></p>
</section>

<!-- PAYMENT -->
<section class="text-center p-5">
<button onclick="payNow()" class="bg-green-500 text-white px-4 py-2">Pay Now</button>
</section>

<a href="https://wa.me/919999999999" class="whatsapp">💬</a>

<script>
// LOGIN
function login(){
 if(u.value==="admin" && p.value==="1234"){
  login.style.display="none";
 } else alert("Wrong");
}

// ADD PRODUCT
function addProduct(){
 let reader=new FileReader();
 reader.onload=function(){
  let div=document.createElement('div');
  div.className="bg-white p-3 product";
  div.innerHTML=`<img src="${reader.result}"><h3>${name.value}</h3><p>₹${price.value}</p><p>${desc.value}</p><button onclick="order('${name.value}','${price.value}')">Order</button>`;
  products.appendChild(div);
 }
 reader.readAsDataURL(img.files[0]);
}

// ORDER
function order(n,p){
 let msg=`Order ${n} ₹${p}`;
 window.open(`https://wa.me/919999999999?text=${msg}`);
}

// AI CHAT
async function askAI(){
 res.innerText="Thinking...";
 try{
 let r=await fetch("https://api.openai.com/v1/chat/completions",{
 method:"POST",
 headers:{"Content-Type":"application/json","Authorization":"Bearer YOUR_API_KEY_HERE"},
 body:JSON.stringify({model:"gpt-4o-mini",messages:[{role:"system",content:"You are a welding business assistant"},{role:"user",content:chat.value}]})
 });
 let d=await r.json();
 res.innerText=d.choices[0].message.content;
 }catch{res.innerText="Use WhatsApp"}
}

// PAYMENT
function payNow(){
 var options={key:"YOUR_RAZORPAY_KEY",amount:50000,currency:"INR",name:"Vandana Fabrication",handler:function(){alert("Payment Success")}};
 var rzp=new Razorpay(options);
 rzp.open();
}
</script>

</body>
</html>
