<template>
  <div class="todo">
     <input type="checkbox" v-model="estTermine" @change="changeTodoState"/>


      <ul class="text-date-todo">
          <li class="test-todo">{{ nom }}</li>
          <li class="date-todo">{{ description }}</li>
          <li class="date-todo">{{ formateDate }}</li>
      </ul>
      <div class="edit-delete-todo">
        <button class="update-todo-button" @click="changeDisplayState">✎</button>
        <button class="delete-todo-button" @click="deleteTodo">🗑</button>
      </div>
      <ModifierTodo 
        class="update-todo" 
        :class="{'display-flex': displayFlex}"
        :nom="this.nom"
        :description="this.description"
        :dateFin="this.dateFin"
        :liste_id="this.liste_id"
        :listes="this.listes"
        @update-todo="emitUpdate"
        @cancel-modif="changeDisplayState"
       ></ModifierTodo>
  </div>
</template>

<script>
import ModifierTodo from './ModifierTodo.vue';

export default {
    name: 'TodoComponent',
    components: {
        ModifierTodo
    },
    data() {
        return {
            estTermine: this.termine,
            displayFlex: false
        }
    },
    props: {
        id: {
            type: Number,
            required: true
        },
        nom: {
            type: String,
            required: true
        },
        description: {
            type:String,
            required: true
        },
        dateFin: {
            type: String
        },
        termine: {
            type: Boolean
        },
        liste_id: {
            type: Number
        },
        listes: {
            type: Array,
            required: true
        }
    },
    computed: {
        formateDate() {
            if(this.dateFin) {
                let date = new Date(this.dateFin);
                return `${date.getDate() < 10 ? '0'+date.getDate() : date.getDate() }/${(date.getMonth() + 1) < 10 ? '0'+(date.getMonth() + 1) : date.getMonth() + 1 }/${date.getFullYear()}`
            } else {
                return '';
            }
        }
    },
    methods: {
       changeTodoState() {
            this.$emit('change-todo-state', {
               termine: this.estTermine
            });
        },
        deleteTodo() {
            this.$emit('delete-todo', {});
        },
        changeDisplayState() {
            this.displayFlex = !this.displayFlex
        },
        emitUpdate(payload) {
            this.$emit('change-todo-state', payload);
            this.changeDisplayState();
        },

    }

    
}
</script>
