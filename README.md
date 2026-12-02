# Angle-Inlet-Games
Here's a few games brought to you from the mind of a Walleye using the power of Magnesium to compel him.
<br>
<span id='urmom'>Ur mom</span>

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
