<template>
    <div class="form-title-add">
        <h2>Nouvelle liste</h2>
        <form class="add-list-form">
            <input type="text" v-model="newListe.nom" placeholder="Nom de la liste" />
            <div class="buttons">   
                <button class="cancel-button" @click.prevent="cancelCreation">Annuler</button>
                <button class="add-button" :disabled="!formValid" @click.prevent="addNewListe">Ajouter</button>
            </div>
        </form>
    </div>
</template>

<script>

export default {
    name: 'AjouterListe',
    data(){
        return {
            newListe: {
                nom: ''
            }
        }
    },
    computed: {
        formValid() {
            if(this.newListe.nom !== '') {
                return true;
            } else {
                return false;
            }
        }
    },
    methods: {
        addNewListe() {
            this.$emit('add-new-list', {
                ...this.newListe
            })
            
        },
        cancelCreation() {
            this.$emit('cancel-list-creation');
        }
        
        
    }

}
</script>
