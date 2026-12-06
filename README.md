# att
تسجيل حضور 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>تسجيل الحضور</title>
<style>
  body{font-family:Tahoma;background:#f1f5f9;margin:0;padding:15px}
  .box{background:#fff;max-width:450px;margin:auto;padding:20px;border-radius:15px;box-shadow:0 2px 10px #0002}
  h2{text-align:center;color:#1e40af;margin:0}
  p{text-align:center;color:#666;font-size:13px}
  label{display:block;margin-top:15px;font-weight:bold}
  input,select{width:100%;padding:12px;margin-top:5px;border:1px solid #ddd;border-radius:10px;box-sizing:border-box;font-size:15px}
  button{width:100%;padding:14px;margin-top:20px;background:#2563eb;color:#fff;border:0;border-radius:10px;font-size:17px;font-weight:bold}
  .note{background:#fef9c3;padding:10px;border-radius:10px;font-size:12px;margin-top:15px;text-align:center}
</style>
</head>
<body>
<div class="box">
  <h2 id="title">سكشن تاكيو احمد 2</h2>
  <p id="date">الأربعاء 2 ديسمبر 2026</p>

  <form id="myForm">
    <label>اسم الطالب</label>
    <input type="text" id="name" placeholder="اكتب اسمك بالكامل" required>

    <label>الفرقة الدراسية</label>
    <select id="grade" required>
      <option value="">اختر الفرقة</option>
      <option>الفرقة الأولى</option>
      <option>الفرقة الثانية</option>
      <option>الفرقة الثالثة</option>
      <option>الفرقة الرابعة</option>
    </select>

    <label>القسم</label>
    <select id="dept" required>
      <option value="">اختر القسم</option>
      <option>جيوماتيكس</option>
      <option>مساحة</option>
      <option>نظم معلومات جغرافية</option>
    </select>

    <label>الباسورد</label>
    <input type="password" id="pass" placeholder="باسورد السكشن" required>

    <div class="note">سيتم تحديد موقعك الجغرافي تلقائيا عند الإرسال. اسمح للمتصفح بالوصول إلى الموقع. يسمح بتسجيل واحد فقط من كل جهاز.</div>

    <button type="submit">إرسال الحضور</button>
  </form>
  <p id="msg"></p>
</div>

<script>
  // 1 - منع التسجيل مرتين من نفس الموبايل
  if(localStorage.getItem("done")){
    document.getElementById("myForm").innerHTML = "<h3 style='text-align:center;color:green'>تم تسجيل حضورك من قبل ✅</h3>";
  }

  // 2 - الباسورد بتاع السكشن - غيره زي ما انت عايز
  const CORRECT_PASS = "1234";

  document.getElementById("myForm").addEventListener("submit", function(e){
    e.preventDefault();
    const pass = document.getElementById("pass").value;
    if(pass !== CORRECT_PASS){
      alert("الباسورد غلط!");
      return;
    }

    // 3 - تحديد المكان
    navigator.geolocation.getCurrentPosition(function(pos){
      const data = {
        name: document.getElementById("name").value,
        grade: document.getElementById("grade").value,
        dept: document.getElementById("dept").value,
        lat: pos.coords.latitude,
        lng: pos.coords.longitude,
        time: new Date().toLocaleString("ar-EG")
      };
      console.log(data);
      // هنا هنبعت البيانات لجوجل شيت
      localStorage.setItem("done","yes");
      document.getElementById("msg").innerHTML = "تم تسجيل حضورك بنجاح ✅";
      alert("تم تسجيل حضورك: " + data.name);
    }, function(){
      alert("ل
