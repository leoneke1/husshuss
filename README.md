# husshuss
my personal website
<section id="penalty-game">
  <h1>💜 RSC ANDERLECHT ⚽</h1>
  <h2>Penalty Challenge</h2>

  <p>Kies waar je de bal trapt!</p>

  <div id="field">
    <div id="goal">🥅</div>
    <div id="keeper">🧤</div>
    <div id="ball">⚽</div>
  </div>

  <div class="buttons">
    <button onclick="shoot('links')">⬅️ Links</button>
    <button onclick="shoot('midden')">⬆️ Midden</button>
    <button onclick="shoot('rechts')">➡️ Rechts</button>
  </div>

  <h2 id="result">Klaar voor de penalty?</h2>
  <p>Doelpunten: <span id="score">0</span></p>
  <p>Pogingen: <span id="attempts">0</span></p>
</section>

<style>
#penalty-game {
  background: #210044;
  color: white;
  text-align: center;
  padding: 25px;
  border-radius: 20px;
  margin: 25px auto;
  max-width: 650px;
  font-family: Arial, sans-serif;
}
#field {
  position: relative;
  height: 210px;
  background: #247b42;
  border: 5px solid white;
  border-radius: 12px;
  margin: 20px auto;
  overflow: hidden;
}
#goal {
  font-size: 65px;
  position: absolute;
  top: 5px;
  left: 50%;
  transform: translateX(-50%);
}
#keeper {
  position: absolute;
  top: 65px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 45px;
}
#ball {
  position: absolute;
  bottom: 12px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 35px;
}
#penalty-game button {
  background: #a64dff;
  color: white;
  border: 0;
  padding: 12px 18px;
  margin: 5px;
  border-radius: 10px;
  cursor: pointer;
  font-weight: bold;
}
#penalty-game button:hover {
  background: #d0a0ff;
  color: #210044;
}
</style>

<script>
let score = 0;
let attempts = 0;

function shoot(direction) {
  const choices = ["links", "midden", "rechts"];
  const keeper = choices[Math.floor(Math.random() * 3)];

  attempts++;

  if (direction === keeper) {
    document.getElementById("result").textContent =
      "🧤 GESTOPT! De keeper heeft hem!";
  } else {
    score++;
    document.getElementById("result").textContent =
      "⚽ GOOOOOAL! Paars-wit scoort!";
  }

  document.getElementById("score").textContent = score;
  document.getElementById("attempts").textContent = attempts;
  document.getElementById("keeper").textContent =
    keeper === "links" ? "🧤⬅️" :
    keeper === "rechts" ? "➡️🧤" : "🧤";
}
</script>
