const game = document.getElementById("game");
const jumpscare = document.getElementById("jumpscare");
const scream = document.getElementById("scream");
const levelText = document.getElementById("levelText");

let level = 0;

const levels = [

  // LEVEL 1
  [
    [2,0,1,1,1,0,0,1,0,3],
    [1,0,1,0,0,0,1,0,0,1],
    [1,0,1,0,1,0,1,1,0,1],
    [1,0,0,0,1,0,0,0,0,1],
    [1,1,1,0,1,1,1,1,0,1],
    [0,0,1,0,0,0,0,1,0,1],
    [0,1,1,1,1,1,0,1,0,1],
    [0,0,0,0,0,1,0,0,0,1],
    [1,1,1,1,0,1,1,1,0,0],
    [0,0,0,1,0,0,0,1,1,1]
  ],

  // LEVEL 2
  [
    [2,0,1,1,1,1,0,0,0,3],
    [1,0,1,0,0,1,1,1,0,1],
    [1,0,1,0,1,0,0,1,0,1],
    [1,0,0,0,1,0,1,1,0,1],
    [1,1,1,0,1,0,1,0,0,1],
    [0,0,1,0,0,0,1,0,1,1],
    [0,1,1,1,1,0,1,0,1,0],
    [0,0,0,0,1,0,0,0,1,0],
    [1,1,1,0,1,1,1,0,0,0],
    [0,0,0,0,0,0,1,1,1,1]
  ],

  // LEVEL 3
  [
    [2,0,1,1,1,1,1,0,0,3],
    [1,0,1,0,0,0,1,0,1,1],
    [1,0,1,0,1,0,1,0,0,1],
    [1,0,0,0,1,0,1,1,0,1],
    [1,1,1,0,1,0,0,1,0,1],
    [0,0,1,0,1,1,0,1,0,1],
    [0,1,1,0,0,1,0,1,0,1],
    [0,0,0,0,1,1,0,0,0,1],
    [1,1,1,0,1,0,1,1,0,0],
    [0,0,0,0,0,0,0,1,1,1]
  ]

];

let player = { x: 0, y: 0 };

/* LOAD LEVEL */

function loadLevel(){

  game.innerHTML = "";

  levelText.textContent = "Level " + (level + 1);

  let map = levels[level];

  for(let y = 0; y < 10; y++){
    for(let x = 0; x < 10; x++){

      let cell = document.createElement("div");
      cell.classList.add("cell");

      if(map[y][x] === 1){
        cell.classList.add("wall");
      }

      if(map[y][x] === 2){
        cell.classList.add("player");
        cell.innerHTML = "👧";
        player = { x, y };
      }

      if(map[y][x] === 3){
        cell.classList.add("exit");
      }

      game.appendChild(cell);
    }
  }
}

/* INITIAL LOAD */

loadLevel();

/* MOVE PLAYER */

document.addEventListener("keydown", (e) => {

  let map = levels[level];

  let { x, y } = player;

  if(e.key === "ArrowUp") y--;
  if(e.key === "ArrowDown") y++;
  if(e.key === "ArrowLeft") x--;
  if(e.key === "ArrowRight") x++;

  if(map[y] && map[y][x] !== undefined){

    if(map[y][x] !== 1){

      map[player.y][player.x] = 0;

      player = { x, y };

      // EXIT CHECK
      if(map[y][x] === 3){
        nextLevel();
        return;
      }

      map[y][x] = 2;

      loadLevel();
    }
  }
});

/* NEXT LEVEL */

function nextLevel(){

  level++;

  if(level >= levels.length){

    showJumpscare();
    return;
  }

  setTimeout(() => {
    loadLevel();
  }, 800);
}

/* JUMPSCARE */

function showJumpscare(){

  game.style.display = "none";
  levelText.style.display = "none";

  jumpscare.style.display = "flex";

  // SOUND (LOUD MAX)
  scream.currentTime = 0;
  scream.volume = 1.0;

  const playPromise = scream.play();

  if(playPromise !== undefined){
    playPromise.catch(() => {
      console.log("Audio blocked until user interaction");
    });
  }
}