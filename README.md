<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For The Chess</title>

<style>
body {
  background:#111;
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
  margin:0;
  font-family:Arial;
}

#board {
  display:grid;
  grid-template-columns:repeat(2, 45px);
  grid-template-rows:repeat(2, 45px);
}

.cell {
  width:45px;
  height:45px;
  display:flex;
  justify-content:center;
  align-items:center;
  font-size:18px;
  font-weight:bold;
}

.white { background:#fff; color:#000; }
.black { background:#000; color:#fff; }

.selected {
  outline:3px solid lime;
}
</style>
</head>

<body>

<div id="board"></div>

<script>
const board = document.getElementById("board");

let turn = "W";
let selected = null;

let pieces = {
  "0,0":"WK",
  "1,0":"WP",
  "0,1":"BK",
  "1,1":"BP"
};

function draw() {
  board.innerHTML = "";
  for(let y=1;y>=0;y--){
    for(let x=0;x<2;x++){
      const d = document.createElement("div");
      d.className = "cell " + ((x+y)%2==0?"white":"black");
      d.dataset.pos = x+","+y;
      d.textContent = pieces[x+","+y] || "";
      d.onclick = click;
      if(selected==x+","+y) d.classList.add("selected");
      board.appendChild(d);
    }
  }
}

function click() {
  const pos = this.dataset.pos;

  if(!selected){
    if(pieces[pos] && pieces[pos][0]==turn){
      selected = pos;
      draw();
    }
    return;
  }

  const [sx,sy] = selected.split(",").map(Number);
  const [x,y] = pos.split(",").map(Number);

  if(Math.abs(sx-x)+Math.abs(sy-y)!=1){
    selected=null; draw(); return;
  }

  if(pieces[pos] && pieces[pos][0]==turn){
    selected=null; draw(); return;
  }

  delete pieces[selected];
  pieces[pos] = turn=="W" ? pieces[selected] : pieces[selected];

  turn = turn=="W"?"B":"W";
  selected=null;
  draw();
}

draw();
</script>

</body>
</html>
