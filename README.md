<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>ICAI Result - Demo</title>
<style>
body{font-family:Arial;background:#f2f2f2}
.box{width:420px;margin:40px auto;background:#fff;border:1px solid #ccc;padding:20px}
.top{text-align:center;margin-bottom:15px}
.top img{width:40px;vertical-align:middle}
.top span{font-weight:bold;margin-left:8px}
h2{text-align:center}
label{display:block;margin-top:12px}
select,input{width:100%;padding:8px;margin-top:5px}
button{width:100%;padding:10px;margin-top:15px;cursor:pointer}
.hidden{display:none}
.result{text-align:center;margin-top:20px}
table{width:100%;border-collapse:collapse;margin-top:10px}
td,th{border:1px solid #ccc;padding:6px;text-align:center}
</style>
</head>

<body>
<div class="box">

  <!-- Symbol + Text -->
  <div class="top">
    <img src="symbol.png">
    <span>Institute of Chartered Accountants of India</span>
  </div>

  <h2>Result (Demo)</h2>

  <label>Exam Type</label>
  <select id="exam">
    <option value="">--Select--</option>
    <option value="foundation">CA Foundation</option>
    <option value="inter">CA Intermediate</option>
    <option value="final">CA Final</option>
  </select>

  <div id="inputs" class="hidden">
    <label>Roll Number</label>
    <input id="roll">
    <label>Code</label>
    <input id="code">
  </div>

  <button onclick="showResult()">Submit</button>

  <!-- Result Page -->
  <div id="result" class="result hidden">
    <img src="second_image.jpg" width="90"><br><br>

    <table>
      <tr><th>Subject</th><th>Remarks</th></tr>
      <tr><td>Accounting</td><td>—</td></tr>
      <tr><td>Business Laws</td><td>—</td></tr>
      <tr><td>Quantitative Aptitude</td><td>—</td></tr>
    </table>
  </div>

</div>

<script>
exam.onchange=()=>inputs.classList.toggle("hidden",exam.value!=="foundation");

function showResult(){
  if(roll.value==="735661" && code.value==="9811723386"){
    result.classList.remove("hidden");
  }else{
    alert("Invalid Details (Demo)");
  }
}
</script>

</body>
</html>
# icai.result
