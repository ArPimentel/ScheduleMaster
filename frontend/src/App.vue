<template>
  <div id="app">
    <div class="glow glow-a"></div><div class="glow glow-b"></div>
    <header class="topbar">
      <div class="brand"><span class="logo">✓</span><div><strong>ScheduleMaster</strong><small>Mes Todos, sans stress</small></div></div>
      <span v-if="demo" class="badge">Démo publique · données d'exemple</span>
      <span v-else class="badge ok">Connecté au back Spring</span>
    </header>

    <main class="layout">
      <aside class="panel side">
        <p class="eyebrow">Bonjour Arturo</p>
        <h1>Quoi faire<br>ensuite ?</h1>
        <div class="progress"><div class="bar" :style="{width: progression + '%'}"></div></div>
        <p class="muted">{{ terminees }} / {{ todos.length }} tâches terminées · {{ progression }}%</p>
        <div class="stats">
          <div><strong>{{ restantes }}</strong><span>À faire</span></div>
          <div><strong>{{ terminees }}</strong><span>Terminées</span></div>
          <div><strong>{{ listes.length }}</strong><span>Listes</span></div>
        </div>
        <h2>Mes listes</h2>
        <button class="list-item" :class="{active: listeSelect === ''}" @click="listeSelect = ''">Toutes les tâches</button>
        <button v-for="liste in listes" :key="liste.id" class="list-item"
          :class="{active: listeSelect === liste.nom}" @click="listeSelect = liste.nom">
          {{ liste.nom }}<span>{{ compter(liste.id) }}</span>
        </button>
        <button class="ghost" @click="showAddList = true">＋ Nouvelle liste</button>
        <section class="add-list" v-if="showAddList">
          <AjouterListe @add-new-list="addNewListe" @cancel-list-creation="showAddList = false"></AjouterListe>
        </section>
      </aside>

      <section class="panel main-panel">
        <div class="main-head">
          <div><p class="eyebrow">{{ listeSelect || 'Vue globale' }}</p><h2>{{ titre }}</h2></div>
          <label class="switch"><input type="checkbox" v-model="afficherTermines"><span></span>Terminées</label>
        </div>
        <input class="search" v-model="recherche" type="search" placeholder="Rechercher une tâche…">
        <div v-if="todosAAfficher.length" class="todos">
          <TodoComponent v-for="(todo, index) in todosAAfficher" :key="todo.id"
            :id="todo.id" :nom="todo.nom" :description="todo.description"
            :dateFin="todo.dateFin" :termine="todo.termine" :liste_id="todo.liste_id"
            :listes="listes"
            @change-todo-state="payload => changeTodoState(payload, index)"
            @delete-todo="deleteTodo(index)"></TodoComponent>
        </div>
        <div v-else class="empty"><span>✦</span><strong>Rien à faire ici</strong><p>Ajoute une tâche, ou affiche les terminées.</p></div>
        <button class="add-todo-button" @click="displayFlex = true">＋ Nouvelle tâche</button>
      </section>
    </main>

    <section class="add-todo" :class="{'display-flex': displayFlex}" @click.self="displayFlex = false">
      <AjouterTodo :listes="listes" @add-new-todo="addNewTodo" @cancel-todo-creation="displayFlex = false"></AjouterTodo>
    </section>
    <footer>ScheduleMaster · Vue.js + Spring Boot + PostgreSQL · par Arturo Pimentel</footer>
  </div>
</template>

<script>
import axios from 'axios';
import TodoComponent from './components/TodoComponent.vue';
import AjouterTodo from './components/AjouterTodo.vue';
import AjouterListe from './components/AjouterListe.vue';

const API = 'http://localhost:8080';
const DEMO_LISTES = [{id:1,nom:'Travail'},{id:2,nom:'Maison'},{id:3,nom:'Projets'}];
const DEMO_TODOS = [
  {id:1,nom:'Préparer la démo',description:'Montrer ScheduleMaster en ligne, propre et rapide.',dateFin:'2026-12-30',termine:false,liste_id:3},
  {id:2,nom:'Relire le README',description:'Vérifier que le lancement est clair pour un recruteur.',dateFin:'2026-12-31',termine:false,liste_id:1},
  {id:3,nom:'Courses de la semaine',description:'Fruits, légumes, café.',dateFin:'2027-01-02',termine:false,liste_id:2},
  {id:4,nom:'Brancher le front au back',description:'API Spring sur le port 8080.',dateFin:'2026-12-29',termine:true,liste_id:3}
];

export default {
  name: 'app',
  components: { TodoComponent, AjouterTodo, AjouterListe },
  data() {
    return { listes: [], todos: [], listeSelect: '', afficherTermines: true,
      displayFlex: false, showAddList: false, demo: false, recherche: '' };
  },
  async created() {
    try {
      const [l, t] = await Promise.all([
        axios.get(`${API}/listes`, {timeout: 1500}),
        axios.get(`${API}/todos`, {timeout: 1500})]);
      this.listes = l.data; this.todos = t.data;
    } catch (e) {
      this.demo = true;
      const saved = localStorage.getItem('schedulemaster-demo');
      if (saved) { const d = JSON.parse(saved); this.listes = d.listes; this.todos = d.todos; }
      else { this.listes = DEMO_LISTES; this.todos = DEMO_TODOS; }
    }
  },
  methods: {
    saveDemo() { if (this.demo) localStorage.setItem('schedulemaster-demo',
      JSON.stringify({listes: this.listes, todos: this.todos})); },
    compter(id) { return this.todos.filter(t => t.liste_id === id && !t.termine).length; },
    async changeTodoState(newState, indexTodo) {
      const todoMaj = {...this.todosAAfficher[indexTodo], ...newState};
      if (this.demo) {
        const i = this.todos.findIndex(t => t.id === todoMaj.id);
        this.todos[i] = todoMaj; this.todos = [...this.todos]; this.saveDemo(); return;
      }
      const rep = await axios.put(`${API}/todos/${todoMaj.id}`, todoMaj);
      const i = this.todos.findIndex(t => t.id === todoMaj.id);
      this.todos[i] = rep.data; this.todos = [...this.todos];
    },
    async addNewListe(newListe) {
      if (this.demo) { this.listes.push({id: Date.now(), nom: newListe.nom}); }
      else { const rep = await axios.post(`${API}/listes`, newListe); this.listes.push(rep.data); }
      this.showAddList = false; this.saveDemo();
    },
    async addNewTodo(newTodo) {
      const todoData = { nom: newTodo.nom, description: newTodo.description,
        dateFin: newTodo.dateFin, termine: false, liste_id: newTodo.idListe };
      if (this.demo) { this.todos.push({id: Date.now(), ...todoData}); }
      else { const rep = await axios.post(`${API}/todos`, todoData); this.todos.push(rep.data); }
      this.displayFlex = false; this.saveDemo();
    },
    async deleteTodo(indexTodo) {
      const copie = this.todosAAfficher[indexTodo];
      if (!this.demo) await axios.delete(`${API}/todos/${copie.id}`);
      this.todos = this.todos.filter(t => t.id !== copie.id); this.saveDemo();
    }
  },
  computed: {
    terminees() { return this.todos.filter(t => t.termine).length; },
    restantes() { return this.todos.length - this.terminees; },
    progression() { return this.todos.length ? Math.round(this.terminees * 100 / this.todos.length) : 0; },
    titre() { return this.restantes ? `${this.restantes} tâche${this.restantes > 1 ? 's' : ''} à faire` : 'Tout est terminé 🎉'; },
    todosAAfficher() {
      const liste = this.listes.find(l => l.nom === this.listeSelect);
      return this.todos.filter(t =>
        (this.afficherTermines || !t.termine) &&
        (!liste || t.liste_id === liste.id) &&
        (t.nom + ' ' + t.description).toLowerCase().includes(this.recherche.toLowerCase()));
    }
  }
};
</script>

<style>
*{box-sizing:border-box} body{margin:0;font-family:Inter,system-ui,-apple-system,'Segoe UI',Roboto,sans-serif;background:#0f0a1e;color:#f5f2ff}
#app{min-height:100vh;position:relative;overflow-x:hidden;background:radial-gradient(1000px 500px at 15% -10%,#5b21b6 0,transparent 55%),radial-gradient(900px 500px at 95% 0,#0e7490 0,transparent 50%),linear-gradient(160deg,#17102e,#0f0a1e 60%)}
.glow{position:fixed;border-radius:50%;filter:blur(90px);opacity:.45;pointer-events:none}.glow-a{width:340px;height:340px;background:#7c3aed;top:-120px;left:-80px}.glow-b{width:300px;height:300px;background:#0891b2;bottom:-120px;right:-60px}
.topbar{position:relative;z-index:2;display:flex;justify-content:space-between;align-items:center;gap:12px;padding:20px clamp(16px,4vw,44px)}
.brand{display:flex;gap:12px;align-items:center}.brand strong{font-size:20px;letter-spacing:.2px}.brand small{display:block;color:#c4b5fd}
.logo{width:44px;height:44px;border-radius:14px;display:grid;place-items:center;font-size:22px;font-weight:800;color:#fff;background:linear-gradient(135deg,#8b5cf6,#06b6d4);box-shadow:0 10px 30px #7c3aed66}
.badge{padding:8px 14px;border-radius:999px;background:#ffffff14;border:1px solid #ffffff2a;color:#e9d5ff;font-size:13px;white-space:nowrap}.badge.ok{color:#a7f3d0}
.layout{position:relative;z-index:1;display:grid;grid-template-columns:340px 1fr;gap:22px;max-width:1180px;margin:8px auto 30px;padding:0 clamp(14px,3vw,28px)}
.panel{background:#ffffff0d;border:1px solid #ffffff1f;border-radius:26px;padding:26px;backdrop-filter:blur(14px);box-shadow:0 24px 60px #00000055}
.eyebrow{text-transform:uppercase;letter-spacing:.16em;font-size:12px;color:#a5b4fc;margin:0 0 8px;font-weight:700}
h1{font-size:42px;line-height:1.05;margin:0 0 20px} h2{margin:0;font-size:26px}.side h2{font-size:16px;margin:22px 0 10px;color:#ddd6fe}
.progress{height:12px;border-radius:99px;background:#ffffff1a;overflow:hidden}.bar{height:100%;border-radius:99px;background:linear-gradient(90deg,#8b5cf6,#22d3ee);transition:width .5s}
.muted{color:#c4b5fd;font-size:14px}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:18px 0}.stats div{background:#ffffff0f;border:1px solid #ffffff17;border-radius:16px;padding:12px;text-align:center}.stats strong{display:block;font-size:24px}.stats span{font-size:12px;color:#c4b5fd}
.list-item{display:flex;justify-content:space-between;width:100%;padding:13px 15px;margin:6px 0;border-radius:14px;border:1px solid transparent;background:transparent;color:#ede9fe;font-size:15px;cursor:pointer;text-align:left}
.list-item span{background:#ffffff1c;border-radius:99px;padding:1px 9px;font-size:12px}
.list-item:hover{background:#ffffff12}.list-item.active{background:linear-gradient(90deg,#7c3aed,#6d28d9);color:#fff;box-shadow:0 8px 24px #7c3aed55}
.ghost{width:100%;margin-top:10px;padding:12px;border-radius:14px;border:1px dashed #a78bfa88;background:transparent;color:#ddd6fe;cursor:pointer;font-size:15px}
.main-head{display:flex;justify-content:space-between;align-items:center;gap:14px;flex-wrap:wrap}
.switch{display:flex;align-items:center;gap:9px;color:#ddd6fe;cursor:pointer;font-size:14px}.switch input{display:none}
.switch span{width:46px;height:26px;border-radius:99px;background:#ffffff26;position:relative;transition:.25s}
.switch span:after{content:'';position:absolute;width:20px;height:20px;border-radius:50%;background:#fff;top:3px;left:3px;transition:.25s}
.switch input:checked+span{background:#7c3aed}.switch input:checked+span:after{left:23px}
.search{width:100%;margin:18px 0;padding:14px 18px;border-radius:16px;border:1px solid #ffffff24;background:#0f0a1e88;color:#fff;font-size:16px;outline:none}
.search:focus{border-color:#8b5cf6;box-shadow:0 0 0 3px #8b5cf644}
.todos{display:flex;flex-direction:column;gap:12px}
.todo{display:flex;align-items:center;gap:14px;background:#ffffff10;border:1px solid #ffffff1a;border-radius:18px;padding:16px 18px;transition:.2s}
.todo:hover{transform:translateY(-2px);background:#ffffff16}
.todo input[type=checkbox]{width:24px;height:24px;accent-color:#8b5cf6;cursor:pointer;flex:none}
.text-date-todo{list-style:none;margin:0;padding:0;flex:1;min-width:0}
.test-todo{font-weight:600;overflow-wrap:anywhere}.date-todo{color:#a5b4fc;font-size:13px;margin-top:3px}
.edit-delete-todo{display:flex;gap:8px}.edit-delete-todo button{width:40px;height:40px;border-radius:12px;border:1px solid #ffffff22;background:#ffffff10;color:#e9d5ff;cursor:pointer}
.edit-delete-todo button:hover{background:#7c3aed;color:#fff}
.empty{text-align:center;padding:44px 16px;color:#c4b5fd}.empty span{font-size:34px;display:block;color:#8b5cf6}
.add-todo-button{margin-top:20px;width:100%;padding:16px;border:0;border-radius:16px;font-size:16px;font-weight:700;color:#fff;cursor:pointer;background:linear-gradient(90deg,#7c3aed,#0891b2);box-shadow:0 14px 34px #7c3aed55}
.add-todo{display:none;position:fixed;inset:0;z-index:5;background:#07040fd9;justify-content:center;align-items:center;padding:16px}
.add-todo.display-flex{display:flex}
.form-todo-add,.form-title-add{background:#1d1438;border:1px solid #ffffff26;border-radius:22px;padding:24px;width:min(440px,100%);color:#f5f2ff}
.form-todo-add h2,.form-title-add h2{margin:0 0 16px;font-size:20px}
.add-todo-form,.add-list-form,.update-todo-form{display:flex;flex-direction:column;gap:12px}
.add-todo-form input,.add-todo-form textarea,.add-todo-form select,
.add-list-form input,.update-todo-form input,.update-todo-form textarea,.update-todo-form select{
  padding:13px 15px;border-radius:13px;border:1px solid #ffffff2b;background:#0f0a1e;color:#fff;font-size:16px;width:100%}
.buttons{display:flex;justify-content:flex-end;gap:10px;margin-top:6px}
.add-button,.update-button{padding:12px 22px;border:0;border-radius:13px;color:#fff;font-weight:700;cursor:pointer;background:linear-gradient(90deg,#7c3aed,#0891b2)}
.add-button:disabled,.update-button:disabled{opacity:.4;cursor:not-allowed}
.cancel-button{padding:12px 18px;border-radius:13px;border:1px solid #ffffff2b;background:transparent;color:#ddd6fe;cursor:pointer}
.update-todo{display:none}.update-todo.display-flex{display:block;flex-basis:100%}
footer{position:relative;z-index:1;text-align:center;color:#8b7fb8;font-size:13px;padding:0 16px 28px}
@media(max-width:820px){.layout{grid-template-columns:1fr}.side{order:2}.main-panel{order:1}h1{font-size:34px}.badge{display:none}.panel{padding:20px}}
</style>
