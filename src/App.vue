<style>
  main {
    max-width: 600px;
    margin: 40px auto;
    padding: 25px;
    background-color: #ffffff;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    font-family: sans-serif;
}

h1 {
    text-align: center;
    color: #367c8b;
    font-size: 28px;
    border-bottom: 2px solid #a8dce5;
    padding-bottom: 12px;
}

p {
    text-align: center;
    color: #777;
    font-size: 14px;
}

ul {
    padding-left: 25px;
    list-style-type: square;
}

li {
    background-color: #eaf6f8;
    color: #34545b;
    margin: 10px 0;
    padding: 12px;
    border-radius: 6px;
    transition: 0.3s;
}

li:hover {
    background-color: #ccebf0;
    padding-left: 20px;
}

</style>



<template>
<main>
<h1>ที่เที่ยวในจังหวัดน่าน</h1>
<p>จัดทําโดย ณัฏฐกรณ์ กันทา</p>
<ul>
<li>วัดภูมินทร์</li>
<li>ดอยเสมอดาว</li>
<li>บ่อเกลือ</li>
</ul>
</main>

<script setup>
import PlaceCard from './components/PlaceCard.vue'
</script>
</template>