<script>
import FullCalendar from '@fullcalendar/vue3';
import dayGridPlugin from '@fullcalendar/daygrid';
import interactionPlugin from '@fullcalendar/interaction';
import { ref, onMounted } from 'vue';
import rrulePlugin from '@fullcalendar/rrule';
import axios from 'axios';

export default {
  components: {
    FullCalendar
  },

  data() {

    return {
cheminImage: null,
ImageUrl: '',

      selectedDay: [],
      showModal: false,
      newEvent: {
        title: 'test',
        date: '2025-11-11',
        rrule: [{
          freq: 'weekly',
          byweekday: 'mo',
        }]

      },

      titleClass: 'title',
      calendarOptions: {

        weekNumbers: true,
        plugins: [dayGridPlugin, interactionPlugin, rrulePlugin],
        initialView: 'dayGridMonth',
        dateClick: this.openModal,
        weekends: false, // valeure initiale;
        locale: 'fr',
        dayHeaderFormat: {
          weekday: 'long'
        },
        headerToolbar: {
          start: 'title',
          center: 'prev next today bouttonsPerso',
          end: '',
        },
        customButtons: {
          bouttonsPerso: {
            text: 'bouttonPerso'

          }
        },
        events: [
          {
            title: 'envent 1',
            rrule: {
              freq: 'weekly',
              byweekday: ['mo'],
            },
            date: '2025-11-11'
          },
          // {title: 'pétanque', date: '2025-11-12'}
        ],
      },


    }

  },

  mounted() {

    this.calendarOptions.dayCellClassNames = this.AcolorEachDay;
  },

  methods: {

    // AcolorEachDay(dayInfo){
    //   console.log(dayInfo);
    //     if (dayInfo.dow === 1){
    //    this.nonColoredWeek = !this.nonColoredWeek;
    // }
    // return this.nonColoredWeek ? ['rouge']:[]
    // },



    handleDateClick: function (arg) {
      alert('date click (la date) ' + arg.dateStr)
    },
    toggleWeekends: function () {
      this.calendarOptions.weekends = !this.calendarOptions.weekends // permute la visibilitée des weekend sur le calendrier
    },

    openModal(info) {
      this.newEvent.date = info.dateStr || '';
      this.showModal = true;
    },



    addEvent() {

      const calendarApi = this.$refs.calendar.getApi();


      calendarApi.addEvent({
        title: this.newEvent.title,
        date: this.newEvent.date,
        rrule: {
          freq: 'weekly',
          // this pour acceder a la variable reastive selectedday declarée dasn data(), elle viens de la liste avec v-model elle sera 'mo' ou 'tu' par exemple
          byweekday: this.selectedDay, 
          dtstart: this.newEvent.date
        }

      });

      this.showModal = false;
      this.newEvent.title = '';
      this.selectedDay = []; // une fois que cette  variable reactive est déclarée dans data on la remet ici avec this pour y acceder
    },
    // on n'utilise pas le .value sur this.cheminImage , this.message , ImageUrl cest reservé à la programmation coposition mais je suis en OPTION
    async uploadImgEvent(){
      if(!this.cheminImage) return ;
      const formData = new FormData();
      formData.append("fichier", this.cheminImage)

      try {
        const res = await axios.post("http://localhost:3000/upload", formData,{})
        this.message = "Envoie réussi : " + res.data.fichier;
        this.ImageUrl = res.data.fichier ;
      }
      catch(err){
        message= "Erreur : " + message;
      }
    },

    onFileChange(e){
      // e.target.file cest du js natif il fournit le chemin quand on a selectionne le fichier image
      // on ne met pas .value cest pour les ref et pas pour les variables dans data
            this.cheminImage = e.target.files[0]; 
            }
    // 
  }
}
</script>

<template>
  <button @click="joursemaine">test de mehtode</button>

  <div v-if="showModal" class="overlay">
    <div class="modal">
      <h1>Créer un evenement</h1>
      <label for="titre">Titre :</label>
      <input v-model="newEvent.title" />

      <label for="date">Date :</label>
      <input v-model="newEvent.date" disabled>
      <br></br>

      <!--liste de selection avec v-model qui modifie immédiatement la variable reactive selectedDay-->
      <label for="Répéter">Répéter chaque :</label>
      <select name="Répéter" id="Répéter" v-model="selectedDay"> 
        <select name="" id="">Quel jour ?</select>
       <!--chaque option envoie la value dans le tableau reactif déclaré dans data et appellé grace à this 
       dans rrule dans la propriétée byweekday qui signifie qun evenement se répète chaque jour par exemple tous les lundi pour 'mo'-->
        <option value="mo">Lundi</option>  
        <option value="tu">Mardi</option>
        <option value="we">Mercredi</option>
        <option value="th">Jeudi</option>
        <option value="fr">Vendredi</option>
        <option value="sa">Samedi</option>
        <option value="su">Dimanche</option>
      </select>
<!-- envoie de l'image pcorrespondant à l'activitée-->
      <h2>Image de l'activitée</h2>
      <input type="file"  @change="onFileChange"/>
       <!--onFileChange methode js pour ouvrir l'explorateur et selectioner une image-->
      <button @click="uploadImgEvent" v-bind:disabled = "!cheminImage">Envoyer</button>
      
      <button @click="addEvent">Ajouter</button>
      <button @click="showModal = false">Annuler</button>
    </div>
  </div>
  <!-- <h1>Mois afficher : {{ moisCourant}}</h1> contient le mois courant-->
  <div style="background-color: #ed8ef7;">

    <FullCalendar :options="calendarOptions" ref="calendar"> </FullCalendar>
    <!--le v-bind cest le ":" il creer le lien avec la variable reactive calendarOptions -->
  </div>
  <button @click="toggleWeekends">Permuter la visibilitée des weekends</button>


</template>

<style>
/*
:deep(.my-icon){
  font-size: 20px;
  color:#ed8df7;
}
*/
.rouge {
  background-color: rgb(245, 166, 166);
  color: rgb(243, 172, 172);
  font-size: 200%;

}

.bleu {
  background-color: rgb(136, 231, 240);
  font-size: 180%;
  color: #b18af5;
}


.overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal {
  background: white;
  padding: 25px;
  border-radius: 10px;
  width: 300px;
  z-index: 1100;
}

:root {
  --fc-border-color: #ed8df7;
  /*variable de base pour couleure de la grille*/
}

.fc-daygrid-day-frame {
  background: rgb(255, 255, 255);
  border-style: solid;
  /*mettre ca sinon les border ne saffichent pas*/
  border-radius: 25%;
  height: 110px;
  padding: 15%;
  font-size: 200%;
  /*le chiffre du jour*/

}

.fc-button-group {}

.fc-header-toolbar {}

.fc-toolbar {}


.cellStyle {
  padding: 150px;
  color: #ed8ef7;
  border-width: 20%;
  border-style: solid;
  /*mettre ca sinon les border ne saffichent pas*/
  font-size: 130%;

}

/*pour chaque cellule*/
/*pour chaque cellule*/
/*pour chaque cellule*/
/*pour chaque cellule*/

.fc-col-header-cell-cushion {
  /* change le style css des cellules de jours lundi mardi etc*/

  font-size: 40px;
  color: rgb(221, 7, 149);
  border-style: solid;
  border-color: rgb(205, 34, 220);
  border-radius: 20%;
  background-color: white;
}

.fc .fc-toolbar-title {
  /* fc est dans la classe root du calendrier */
  color: rgb(221, 7, 149);
  font-size: 3rem;
  background-color: white;
  font-weight: bold;
  border-radius: 15%;
}
</style>
