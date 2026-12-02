<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Angle Inlet Games</title>
  <style>
  </style>
</head>
<body>
<h1><b>Angle Inlet Games</b></h1>
  <hr>
<main>
<p>Here's a few games brought to you from the mind of a Walleye using the power of Magnesium to compel him.</p>
  <hr>
<span id='urmom'>Ur mom</span>
</main>
<script>
  let unit = 1;
  document.querySelector('#urmom').onclick = function(){
    unit++;
    let text;
    if(unit === 1){
      text = 'Ur Dad';
    } else if(unit === 2){
      text = 'Ur Brother';
    } else {
      text = 'Ur Sister';
      unit = 1;
    }
    return document.getElementById('urmom').textContent = text;
  }
</script>
</body>
</html>
