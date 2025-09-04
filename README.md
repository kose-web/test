<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Gestione Tornei Padel</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f9;
      color: #333;
      margin: 0;
      padding: 20px;
    }
    header {
      text-align: center;
      padding: 20px;
      background: #0073e6;
      color: white;
    }
    h1 {
      margin: 0;
    }
    section {
      margin: 20px 0;
      background: white;
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
    }
    th, td {
      border: 1px solid #ddd;
      padding: 10px;
      text-align: center;
    }
    th {
      background: #0073e6;
      color: white;
    }
  </style>
</head>
<body>
  <header>
    <h1>🏆 Gestione Tornei Padel</h1>
    <p>Prototipo software by GeneralPrinting</p>
  </header>

  <!-- Sezione squadre -->
  <section>
    <h2>Squadre iscritte</h2>
    <ul id="teamsList"></ul>
    <input type="text" id="teamName" placeholder="Nome squadra">
    <button onclick="addTeam()">Aggiungi squadra</button>
  </section>

  <!-- Sezione partite -->
  <section>
    <h2>Partite</h2>
    <table id="matchesTable">
      <tr>
        <th>Squadra A</th>
        <th>Squadra B</th>
        <th>Risultato</th>
      </tr>
    </table>
    <button onclick="generateMatch()">Genera partita casuale</button>
  </section>

  <!-- Sezione classifica -->
  <section>
    <h2>Classifica</h2>
    <table id="rankingTable">
      <tr>
        <th>Squadra</th>
        <th>Punti</th>
      </tr>
    </table>
  </section>

  <script>
    let teams = [];
    let ranking = {};

    function addTeam() {
      const name = document.getElementById("teamName").value.trim();
      if (name && !teams.includes(name)) {
        teams.push(name);
        ranking[name] = 0;
        updateTeams();
        updateRanking();
      }
      document.getElementById("teamName").value = "";
    }

    function updateTeams() {
      const list = document.getElementById("teamsList");
      list.innerHTML = "";
      teams.forEach(t => {
        let li = document.createElement("li");
        li.textContent = t;
        list.appendChild(li);
      });
    }

    function generateMatch() {
      if (teams.length < 2) {
        alert("Servono almeno 2 squadre!");
        return;
      }
      let [a, b] = pickTwoTeams();
      let scoreA = Math.floor(Math.random() * 6);
      let scoreB = Math.floor(Math.random() * 6);

      let row = document.createElement("tr");
      row.innerHTML = `<td>${a}</td><td>${b}</td><td>${scoreA} - ${scoreB}</td>`;
      document.getElementById("matchesTable").appendChild(row);

      // Aggiornamento punteggi (3-1-0)
      if (scoreA > scoreB) ranking[a] += 3;
      else if (scoreB > scoreA) ranking[b] += 3;
      else { ranking[a] += 1; ranking[b] += 1; }

      updateRanking();
    }

    function updateRanking() {
      const table = document.getElementById("rankingTable");
      table.innerHTML = "<tr><th>Squadra</th><th>Punti</th></tr>";
      Object.entries(ranking)
        .sort((a, b) => b[1] - a[1])
        .forEach(([team, points]) => {
          let row = document.createElement("tr");
          row.innerHTML = `<td>${team}</td><td>${points}</td>`;
          table.appendChild(row);
        });
    }

    function pickTwoTeams() {
      let shuffled = teams.sort(() => 0.5 - Math.random());
      return [shuffled[0], shuffled[1]];
    }
  </script>
</body>
</html>
