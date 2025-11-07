<template>
  <div id="app">
    <div class="container">
      <h1>Календарь</h1>
      
      <div class="controls">
        <div class="control-group">
          <label for="initial-date">Начальная дата (год-месяц-день):</label>
          <input 
            id="initial-date"
            type="text" 
            v-model="initialDateInput" 
            :placeholder="currentDatePlaceholder"
            @input="updateInitialDate"
          />
        </div>
        
        <div class="control-group">
          <label for="locale">Язык:</label>
          <select id="locale" v-model="selectedLocale">
            <option value="ru">Русский</option>
            <option value="en">English</option>
          </select>
        </div>
      </div>
      
      <Calendar 
        :initial-date="initialDate" 
        :locale="selectedLocale"
        @date-selected="onDateSelected"
      />
      
      <div class="result" v-if="selectedDate">
        <h3>Выбранная дата:</h3>
        <p class="date-display">{{ selectedDate }}</p>
      </div>
    </div>
  </div>
</template>

<script>
import Calendar from './components/Calendar.vue';

export default {
  name: 'App',
  components: {
    Calendar
  },
  data() {
    return {
      initialDate: null,
      initialDateInput: '',
      selectedLocale: 'ru',
      selectedDate: null
    };
  },
  computed: {
    currentDatePlaceholder() {
      return new Date().toISOString().slice(0, 10);
    }
  },
  methods: {
    updateInitialDate() {
      if (/^\d{4}-\d{2}-\d{2}$/.test(this.initialDateInput)) {
        this.initialDate = this.initialDateInput;
      } else if (!this.initialDateInput) {
        this.initialDate = null;
      }
    },
    onDateSelected(formattedDate) {
      this.selectedDate = formattedDate;
    }
  }
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea, #764ba2);
  padding: 40px 20px;
}

.container {
  max-width: 500px;
  margin: 0 auto;
}

h1 {
  text-align: center;
  color: white;
  margin-bottom: 30px;
  font-size: 32px;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.controls {
  background: white;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 20px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.control-group {
  margin-bottom: 15px;
}

.control-group:last-child {
  margin-bottom: 0;
}

label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  color: #333;
  font-size: 14px;
}

input[type="text"] {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}

select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}

input[type="text"]:focus {
  outline: none;
  border-color: #667eea;
}

select:focus {
  outline: none;
  border-color: #667eea;
}

.result {
  background: white;
  padding: 20px;
  border-radius: 8px;
  margin-top: 20px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  text-align: center;
}

.result h3 {
  margin-bottom: 10px;
  color: #333;
  font-size: 18px;
}

.date-display {
  font-size: 24px;
  font-weight: 600;
  color: #667eea;
  margin: 0;
}
</style>


