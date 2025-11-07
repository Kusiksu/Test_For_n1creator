<template>
  <div class="calendar">
    <div class="calendar-header">
      <button @click="previousMonth" class="nav-button">‹</button>
      <h2 class="month-year">{{ currentMonthName }} {{ currentYear }}</h2>
      <button @click="nextMonth" class="nav-button">›</button>
    </div>
    
    <div class="calendar-weekdays">
      <div 
        v-for="day in weekdays" 
        :key="day" 
        class="weekday"
      >
        {{ day }}
      </div>
    </div>
    
    <div class="calendar-days">
      <div 
        v-for="day in calendarDays" 
        :key="day.key"
        :class="[
          'day',
          {
            'other-month': day.otherMonth,
            'today': day.isToday,
            'selected': day.isSelected
          }
        ]"
        @click="selectDate(day.date)"
      >
        {{ day.day }}
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Calendar',
  props: {
    initialDate: {
      type: String,
      default: null
    },
    locale: {
      type: String,
      default: 'ru'
    }
  },
  data() {
    return {
      currentDate: null,
      selectedDate: null
    };
  },
  computed: {
    currentYear() {
      return this.currentDate.getFullYear();
    },
    currentMonth() {
      return this.currentDate.getMonth();
    },
    currentMonthName() {
      const localeMap = this.locale === 'en' ? 'en-US' : 'ru-RU';
      return new Intl.DateTimeFormat(localeMap, { month: 'long' }).format(this.currentDate);
    },
    weekdays() {
      const localeMap = this.locale === 'en' ? 'en-US' : 'ru-RU';
      const formatter = new Intl.DateTimeFormat(localeMap, { weekday: 'short' });
      const baseDate = new Date(2024, 0, 1);
      const days = [];
      for (let i = 0; i < 7; i++) {
        const date = new Date(baseDate);
        date.setDate(baseDate.getDate() + i);
        days.push(formatter.format(date));
      }
      return days;
    },
    calendarDays() {
      const year = this.currentYear;
      const month = this.currentMonth;
      const firstDay = new Date(year, month, 1);
      const lastDay = new Date(year, month + 1, 0);
      
      let firstDayOfWeek = firstDay.getDay();
      firstDayOfWeek = firstDayOfWeek === 0 ? 6 : firstDayOfWeek - 1;
      
      const days = [];
      const today = this.resetTime(new Date());
      const selected = this.selectedDate ? this.resetTime(new Date(this.selectedDate)) : null;
      
      const prevMonthDays = new Date(year, month, 0).getDate();
      for (let i = firstDayOfWeek - 1; i >= 0; i--) {
        const dayNum = prevMonthDays - i;
        const date = new Date(year, month - 1, dayNum);
        days.push(this.createDayObject(dayNum, date, true, today, selected));
      }
      
      for (let dayNum = 1; dayNum <= lastDay.getDate(); dayNum++) {
        const date = new Date(year, month, dayNum);
        days.push(this.createDayObject(dayNum, date, false, today, selected));
      }
      
      const remainingDays = 42 - days.length;
      for (let dayNum = 1; dayNum <= remainingDays; dayNum++) {
        const date = new Date(year, month + 1, dayNum);
        days.push(this.createDayObject(dayNum, date, true, today, selected));
      }
      
      return days;
    }
  },
  watch: {
    initialDate: {
      immediate: true,
      handler(newDate) {
        if (newDate) {
          const [year, month, day] = newDate.split('-').map(Number);
          this.currentDate = new Date(year, month - 1, day);
          this.selectedDate = new Date(year, month - 1, day);
        } else {
          const now = new Date();
          this.currentDate = new Date(now.getFullYear(), now.getMonth(), 1);
          this.selectedDate = new Date(now);
        }
      }
    }
  },
  methods: {
    resetTime(date) {
      const d = new Date(date);
      d.setHours(0, 0, 0, 0);
      return d;
    },
    createDayObject(dayNum, date, otherMonth, today, selected) {
      return {
        day: dayNum,
        date: date,
        otherMonth: otherMonth,
        isToday: this.isSameDay(date, today),
        isSelected: selected && this.isSameDay(date, selected),
        key: `${otherMonth ? (date.getMonth() < this.currentMonth ? 'prev' : 'next') : 'current'}-${dayNum}`
      };
    },
    previousMonth() {
      this.currentDate = new Date(this.currentYear, this.currentMonth - 1, 1);
    },
    nextMonth() {
      this.currentDate = new Date(this.currentYear, this.currentMonth + 1, 1);
    },
    selectDate(date) {
      this.selectedDate = this.resetTime(new Date(date));
      
      if (date.getMonth() !== this.currentMonth || date.getFullYear() !== this.currentYear) {
        this.currentDate = new Date(date.getFullYear(), date.getMonth(), 1);
      }
      
      this.$emit('date-selected', this.formatDate(this.selectedDate), this.selectedDate);
    },
    isSameDay(date1, date2) {
      if (!date1 || !date2) return false;
      return date1.getFullYear() === date2.getFullYear() &&
             date1.getMonth() === date2.getMonth() &&
             date1.getDate() === date2.getDate();
    },
    formatDate(date) {
      const pad = n => n < 10 ? '0' + n : n;
      return `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())}`;
    }
  }
};
</script>

<style scoped>
.calendar {
  max-width: 400px;
  margin: 0 auto;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 20px;
  background: #fff;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  font-family: Arial, sans-serif;
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.nav-button {
  background: #f5f5f5;
  border: none;
  border-radius: 4px;
  width: 36px;
  height: 36px;
  cursor: pointer;
  font-size: 24px;
  color: #333;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}

.nav-button:hover {
  background: #e0e0e0;
}

.nav-button:active {
  background: #d0d0d0;
}

.month-year {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
  color: #333;
}

.calendar-weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
  margin-bottom: 8px;
}

.weekday {
  text-align: center;
  font-weight: 600;
  font-size: 12px;
  color: #666;
  padding: 8px 0;
}

.calendar-days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
}

.day {
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  border-radius: 4px;
  font-size: 14px;
  transition: all 0.2s;
  color: #333;
}

.day:hover {
  background: #f0f0f0;
}

.day.other-month {
  color: #ccc;
}

.day.today {
  background: #e3f2fd;
  color: #1976d2;
  font-weight: 600;
}

.day.selected {
  background: #1976d2;
  color: #fff;
  font-weight: 600;
}

.day.other-month:hover {
  background: #f5f5f5;
}
</style>


