<template>
    <div class="form-todo-add">
        <h2>Nouvelle tâche</h2>
        <form class="add-todo-form">
            <input type="text" v-model="newTodo.nom" placeholder="Titre" />
            <textarea type="text" v-model="newTodo.description" placeholder="Description"></textarea>
            <input type="date" v-model="newTodo.dateFin" placeholder="Date" />
            <select v-model="newTodo.idListe">
                <option v-for="liste in listes" :key="liste.id" :value="liste.id" selected>{{ liste.nom }}</option>
            </select>
            <div class="buttons">   
                <button class="cancel-button" @click.prevent="$emit('cancel-todo-creation')">Annuler</button>
                <button class="add-button" :disabled="!formValid" @click.prevent="addNewTodo">Ajouter</button>
            </div>
        </form>
    </div>
</template>

<script>

export default {
    name: 'AjouterTodo',
    data(){
        return {
            newTodo: {
                nom: '',
                description: '',
                dateFin: '',
                idListe: 0
                
            }
        }
    },
    props: {
        listes: {
            type: Array,
            required: true
        }
    },
    computed: {
        formValid() {
            if(this.newTodo.nom !== '' && this.newTodo.description !== '' && this.newTodo.idListe !== 0) {
                return true;
            } else {
                return false;
            }
        }
    },
    methods: {
        addNewTodo() {
            this.$emit('add-new-todo', {
                ...this.newTodo
            })
        }


        
        
    }

}
</script>
