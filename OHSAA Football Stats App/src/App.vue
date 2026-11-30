<script setup>
import { ref } from "vue";

const gclSouth = ref([
  { rank: 1, name: "Elder Panthers", wins: 0, losses: 0 },
  { rank: 2, name: "St. Xavier Bombers", wins: 0, losses: 0 },
  { rank: 3, name: "Moeller Crusaders", wins: 0, losses: 0 },
  { rank: 4, name: "LaSalle Lancers", wins: 0, losses: 0 },
]);
function clearGCL() {
  gclSouth.value.forEach((team) => {
    // Set the team's wins back to 0
    team.wins = 0;

    // Set the team's losses back to 0
    team.losses = 0;
  });
}
const gclNorth = ref([
  { rank: 1, name: "Badin Rams", wins: 0, losses: 0 },
  { rank: 2, name: "McNicholas Rockets", wins: 0, losses: 0 },
  { rank: 3, name: "Archbishop Alter Knights", wins: 0, losses: 0 },
  { rank: 4, name: "Chaminade Julienne Eagles", wins: 0, losses: 0 },
  { rank: 5, name: "Bishop Fenwick", wins: 0, losses: 0 },
  { rank: 6, name: "Carroll Patriots", wins: 0, losses: 0 },
]);
function cleargclNorth() {
  gclNorth.value.forEach((team) => {
    // Set the team's wins back to 0
    team.wins = 0;

    // Set the team's losses back to 0
    team.losses = 0;
  });
}
const mvcScarlet = ref([
  {
    rank: 1,
    name: "Cincinnati Hills Christian Academy Eagles",
    wins: 0,
    losses: 0,
  },
  { rank: 2, name: "Purcell Marian Caveliers", wins: 0, losses: 0 },
  { rank: 3, name: "Roger Bacon Spartans", wins: 0, losses: 0 },
  { rank: 4, name: "Summit Country Day Knights", wins: 0, losses: 0 },
]);
function clearmvcScarlet() {
  mvcScarlet.value.forEach((team) => {
    // Set the team's wins back to 0
    team.wins = 0;

    // Set the team's losses back to 0
    team.losses = 0;
  });
}
const gmc = ref([
  { rank: 1, name: "Princeton Vikings", wins: 0, losses: 0 },
  { rank: 2, name: "Lakota West Firebirds", wins: 0, losses: 0 },
  { rank: 3, name: "Middletown Middies", wins: 0, losses: 0 },
  { rank: 4, name: "Fairfield Indians", wins: 0, losses: 0 },
  { rank: 5, name: "Lakota East Thunderbirds", wins: 0, losses: 0 },
  { rank: 6, name: "Colerain Cardinals", wins: 0, losses: 0 },
  { rank: 7, name: "Mason Comets", wins: 0, losses: 0 },
  { rank: 8, name: "Oak Hills Highlanders", wins: 0, losses: 0 },
  { rank: 9, name: "Hamilton Big Blue", wins: 0, losses: 0 },
  { rank: 10, name: "Sycamore Aviators", wins: 0, losses: 0 },
]);
function clearGMC() {
  gmc.value.forEach((team) => {
    // Set the team's wins back to 0
    team.wins = 0;

    // Set the team's losses back to 0
    team.losses = 0;
  });
}

const ecc = ref([
  { rank: 1, name: "Anderson Raptors", wins: 0, losses: 0 },
  { rank: 2, name: "Winton Woods Warriors", wins: 0, losses: 0 },
  { rank: 3, name: "Lebanon Warriors", wins: 0, losses: 0 },
  { rank: 4, name: "Little Miami Panthers", wins: 0, losses: 0 },
  { rank: 5, name: "Kings Knights", wins: 0, losses: 0 },
  { rank: 6, name: "Turpin Spartans", wins: 0, losses: 0 },
  { rank: 7, name: "West Clermont Wolves", wins: 0, losses: 0 },
  { rank: 8, name: "Loveland Tigers", wins: 0, losses: 0 },
  { rank: 9, name: "Milford Eagles", wins: 0, losses: 0 },
  { rank: 10, name: "Walnut Hills Eagles", wins: 0, losses: 0 },
]);
function clearECC() {
  ecc.value.forEach((team) => {
    // Set the team's wins back to 0
    team.wins = 0;

    // Set the team's losses back to 0
    team.losses = 0;
  });
}

const metro = ref([
  { rank: 1, name: "Withrow Tigers", wins: 0, losses: 0 },
  { rank: 2, name: "Taft Senators", wins: 0, losses: 0 },
  { rank: 3, name: "Hughes Big Red", wins: 0, losses: 0 },
  { rank: 4, name: "Aiken Bulldogs", wins: 0, losses: 0 },
  { rank: 5, name: "Western Hills Mustangs", wins: 0, losses: 0 },
  { rank: 6, name: "Woodward Bulldogs", wins: 0, losses: 0 },
]);
function clearmetro() {
  metro.value.forEach((team) => {
    // Set the team's wins back to 0
    team.wins = 0;

    // Set the team's losses back to 0
    team.losses = 0;
  });
}
</script>

<template>
  <header><h1>Southwest OHSAA Football Rankings</h1></header>
  <div class="conference-grid">
    <section class="conference-card">
      <h2>Greater Catholic League South</h2>
      <table>
        <thead>
          <tr>
            <th>Team</th>
            <th>Wins</th>
            <th>Losses</th>
            <th>Actions</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="team in gclSouth" :key="team.rank">
            <td>{{ team.name }}</td>
            <td>{{ team.wins }}</td>
            <td>{{ team.losses }}</td>
            <td>
              <button @click="team.wins++">Add 1 Win</button>
              <button @click="team.losses++">Add 1 Loss</button>
            </td>
          </tr>
        </tbody>
      </table>
      <button @click="clearGCL">Clear GCL South Rankings</button>
    </section>
    <!-- GCL Co-Ed -->
    <section class="conference-card">
      <h2>Greater Catholic League North</h2>
      <table>
        <thead>
          <tr>
            <th>Team</th>
            <th>Wins</th>
            <th>Losses</th>
            <th>Actions</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="team in gclNorth" :key="team.rank">
            <td>{{ team.name }}</td>
            <td>{{ team.wins }}</td>
            <td>{{ team.losses }}</td>
            <td>
              <button @click="team.wins++">Add 1 Win</button>
              <button @click="team.losses++">Add 1 Loss</button>
            </td>
          </tr>
        </tbody>
      </table>

      <button @click="cleargclCoed">Clear GCL North Rankings</button>
    </section>

    <!-- Miami Valley Conference -->
    <section class="conference-card">
      <h2>Miami Valley Conference</h2>
      <table>
        <thead>
          <tr>
            <th>Team</th>
            <th>Wins</th>
            <th>Losses</th>
            <th>Actions</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="team in mvcScarlet" :key="team.rank">
            <td>{{ team.name }}</td>
            <td>{{ team.wins }}</td>
            <td>{{ team.losses }}</td>
            <td>
              <button @click="team.wins++">Add 1 Win</button>
              <button @click="team.losses++">Add 1 Loss</button>
            </td>
          </tr>
        </tbody>
      </table>

      <button @click="clearmvcScarlet">Clear MVC Scarlet Rankings</button>
    </section>
    <!-- GMC -->
    <section class="conference-card">
      <h2>Greater Miami Conference</h2>
      <table>
        <thead>
          <tr>
            <th>Team</th>
            <th>Wins</th>
            <th>Losses</th>
            <th>Actions</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="team in gmc" :key="team.rank">
            <td>{{ team.name }}</td>
            <td>{{ team.wins }}</td>
            <td>{{ team.losses }}</td>
            <td>
              <button @click="team.wins++">Add 1 Win</button>
              <button @click="team.losses++">Add 1 Loss</button>
            </td>
          </tr>
        </tbody>
      </table>

      <button @click="clearGMC">Clear GMC Rankings</button>
    </section>

    <!-- ECC -->
    <section class="conference-card">
      <h2>Eastern Cincinnati Conference</h2>
      <table>
        <thead>
          <tr>
            <th>Team</th>
            <th>Wins</th>
            <th>Losses</th>
            <th>Actions</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="team in ecc" :key="team.rank">
            <td>{{ team.name }}</td>
            <td>{{ team.wins }}</td>
            <td>{{ team.losses }}</td>
            <td>
              <button @click="team.wins++">Add 1 Win</button>
              <button @click="team.losses++">Add 1 Loss</button>
            </td>
          </tr>
        </tbody>
      </table>

      <button @click="clearECC">
        Clear Eastern Cincinnati Conference Rankings
      </button>
    </section>

    <!-- GMC -->
    <section class="conference-card">
      <h2>Cincinnati Metro Conference</h2>
      <table>
        <thead>
          <tr>
            <th>Team</th>
            <th>Wins</th>
            <th>Losses</th>
            <th>Actions</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="team in metro" :key="team.rank">
            <td>{{ team.name }}</td>
            <td>{{ team.wins }}</td>
            <td>{{ team.losses }}</td>
            <td>
              <button @click="team.wins++">Add 1 Win</button>
              <button @click="team.losses++">Add 1 Loss</button>
            </td>
          </tr>
        </tbody>
      </table>

      <button @click="clearmetro">
        Clear Cincinnati Metro Conference Rankings
      </button>
    </section>
  </div>
</template>

<style scoped>
button {
  margin: 3px;
  padding: 6px 10px;
  cursor: pointer;
}

.conference-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
  width: 80%;
}

.conference-card {
  background-color: #e5e7eb;
  padding: 15px;
  border-radius: 8px;
  border: 1px solid gray;
  min-width: 0;
}

h2 {
  margin-top: 0;
  text-align: center;
}

table {
  border-collapse: collapse;
  width: 100%;
}
th,
td {
  border: 2px solid black;
  padding: 10px;
  text-align: center;
}

button {
  margin: 3px;
  padding: 6px 10px;
  cursor: pointer;
}

@media (max-width: 750px) {
  .conference-grid {
    grid-template-columns: 1fr;
  }
}

header {
  text-align: center;
}
</style>
