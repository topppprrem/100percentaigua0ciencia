# 100percentaigua0ciencia
<!DOCTYPE html>
<html lang="ca">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Homeopatia: Més Aigua que Ciència</title>
  <style>
    body { font-family: sans-serif; margin: 0; padding: 0; background: #f0faf0; }
    header { background: linear-gradient(135deg, #7cd3ff, #6be08b); padding: 50px 20px; text-align: center; color: #003b1f; }
    header img { max-width: 200px; filter: drop-shadow(0 0 6px #ffffffaa); }

    section { padding: 40px 20px; max-width: 900px; margin: auto; }
    h2 { margin-top: 0; cursor: pointer; color: #006c43; }

    .collapsible { border: 1px solid #b4e1c7; border-radius: 10px; background: white; margin-bottom: 15px; overflow: hidden; box-shadow: 0 2px 5px #00000011; transition: 0.3s; }
    .collapsible:hover { box-shadow: 0 4px 10px #00000022; }

    .collapsible-content { display: none; padding: 20px; animation: fadeIn 0.4s; }
    .collapsible.open .collapsible-content { display: block; }

    @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

    table { width: 100%; border-collapse: collapse; margin-top: 20px; }
    th, td { border: 1px solid #a3d7b9; padding: 10px; text-align: left; }
    th { background: #d9f5e4; }

    .quiz-btn { padding: 10px 15px; margin-top: 10px; cursor: pointer; border: none; background: #009966; color: white; border-radius: 6px; font-weight: bold; transition: 0.2s; }
    .quiz-btn:hover { background: #00794f; }

    .quiz-result { margin-top: 10px; font-weight: bold; color: #004d2c; }

    .game-box {
      margin-top: 40px;
      padding: 20px;
      background: white;
      border-radius: 12px;
      border: 1px solid #b4e1c7;
      box-shadow: 0 3px 6px #00000015;
      text-align: center;
    }
    .game-box a { color: #007acc; font-weight: bold; text-decoration: none; }
    .game-box a:hover { text-decoration: underline; }

    footer { background: linear-gradient(135deg, #7cd3ff, #6be08b); padding: 20px; text-align: center; margin-top: 40px; color: #003b1f; }
  </style>
</head>
<body>
  <header>
    <h1>100% aigua, 0% ciència</h1>
    <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/14/Homeopathic-Preparation-Potency-C-200.svg/320px-Homeopathic-Preparation-Potency-C-200.svg.png" alt="Pastilla homeopàtica" />
  </header>

  <section>
    <div class="collapsible">
      <h2 onclick="toggle(this)">Què és l’homeopatia?</h2>
      <div class="collapsible-content">
        <p>L’homeopatia va néixer al segle XVIII de la mà de Samuel Hahnemann. Es basa en dos principis:</p>
        <ul>
          <li><strong>"El similar cura el similar"</strong>: si una substància causa símptomes, una versió ultra-diluïda se suposa que els cura.</li>
          <li><strong>Dilucions extremes</strong>: tan extremes que sovint no queda cap molècula activa.</li>
        </ul>
        <p>És com intentar curar la ressaca mirant una foto d’un got d’aigua. La intenció és maca, però no funcionarà.</p>
      </div>
    </div>

    <div class="collapsible">
      <h2 onclick="toggle(this)">El que diu la ciència</h2>
      <div class="collapsible-content">
        <p>Les revisions científiques més rigoroses mostren que:</p>
        <ul>
          <li>No té efectes demostrats més enllà del placebo.</li>
          <li>Estudis ben dissenyats no troben diferències respecte pastilles de sucre.</li>
          <li>Institucions com l’NHS britànic o l’Associació Mèdica Europea recomanen no utilitzar-la.</li>
        </ul>
        <p>En altres paraules: funciona igual de bé que una abraçada, però una abraçada és gratis i no pretén curar res.</p>
      </div>
    </div>

    <div class="collapsible">
      <h2 onclick="toggle(this)">El poder del placebo</h2>
      <div class="collapsible-content">
        <p>El placebo pot:</p>
        <ul>
          <li>Reduir la percepció del dolor.</li>
          <li>Millorar l’estat d’ànim.</li>
          <li>Fer-te sentir "atès" o cuidat.</li>
        </ul>
        <p>És com quan et diuen que un plat està boníssim i tu ja vas predisposat a gaudir-lo. No canvia la química del menjar, però sí la del cervell.</p>
      </div>
    </div>

    <div class="collapsible">
      <h2 onclick="toggle(this)">Com detectar una pseudociència</h2>
      <div class="collapsible-content">
        <table>
          <tr><th>Símptoma</th><th>Senyal d’alarma</th></tr>
          <tr><td>Manca d’evidència</td><td>Testimonis, anècdotes i històries "miraculoses"</td></tr>
          <tr><td>Promeses exagerades</td><td>"Cura qualsevol cosa"</td></tr>
          <tr><td>Conceptes abstractes</td><td>"Energia", "vibracions", "memòria de l’aigua"</td></tr>
          <tr><td>Rebuig de la crítica</td><td>"La ciència no ho entén perquè està venuda"</td></tr>
        </table>
      </div>
    </div>

    <div class="game-box">
      <h2>Activitat interactiva</h2>
      <p>Fes el joc complet aquí:</p>
      <a href="https://www.educaplay.com/resource-editor/26643513/" target="_blank">👉 Obre l'activitat d'Educaplay</a>
    </div>

  </section>

  <footer>
    <p><strong>Conclusió:</strong> Davant qualsevol dubte de salut, parla amb professionals sanitaris. La informació és poder, però la ciència és encara millor.</p>
  </footer>

  <script>
    function toggle(el){
      const box = el.parentElement;
      box.classList.toggle('open');
    }
  </script>
</body>
</html>
