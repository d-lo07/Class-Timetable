<!-- Timetable.vue -->
<template>
  <div class="app">
    <div class="card">
      <h1 class="title">📚 Class Timetable</h1>

      <!-- Days -->
      <div class="days">
        <button
          v-for="day in days"
          :key="day.name"
          @click="selectedDay = day"
          :class="['day-btn', selectedDay.name === day.name ? 'active' : '']"
        >
          {{ day.name }}
        </button>
      </div>

      <!-- Activities -->
      <div class="schedule">
        <h2>{{ selectedDay.name }} Activities</h2>

        <div
          v-for="activity in selectedDay.activities"
          :key="activity.time"
          class="activity"
        >
          <div>
            <p class="subject">{{ activity.subject }}</p>
            <p class="teacher">{{ activity.teacher }}</p>
          </div>

          <span class="time">{{ activity.time }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const days = [
  {
    name: "Monday",
    activities: [
      {
        subject: "Mathematics",
        teacher: "Mr. Alexandre",
        time: "08:00 AM",
      },
      {
        subject: "English",
        teacher: "Mrs. Evelyne",
        time: "10:00 AM",
      },
    ],
  },

  {
    name: "Tuesday",
    activities: [
      {
        subject: "Physics",
        teacher: "Mr. Innocent",
        time: "09:00 AM",
      },
      {
        subject: "ICT",
        teacher: "Ms. Solange",
        time: "11:00 AM",
      },
    ],
  },

  {
    name: "Wednesday",
    activities: [
      {
        subject: "UI/UX Design",
        teacher: "Mr. Christian",
        time: "08:30 AM",
      },
      {
        subject: "Graphic Design",
        teacher: "Mr. Jean da mour",
        time: "01:00 PM",
      },
    ],
  },

  {
    name: "Thursday",
    activities: [
      {
        subject: "WEB Dev",
        teacher: "Mr. Shaloom",
        time: "09:30 AM",
      },
      {
        subject: "UI/UX Design",
        teacher: "Mr. Christian",
        time: "12:00 PM",
      },
    ],
  },

  {
    name: "Friday",
    activities: [
      {
        subject: "Sports",
        teacher: "Coach Ryan",
        time: "08:00 AM",
      },
      {
        subject: "Programming",
        teacher: "Mr. Thierry",
        time: "02:00 PM",
      },
    ],
  },
];

const selectedDay = ref(days[0]);
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: sans-serif;
}

.app {
  min-height: 100vh;
  background: linear-gradient(to right, #dbeafe, #f0f9ff);
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.card {
  width: 100%;
  max-width: 800px;
  background: white;
  padding: 30px;
  border-radius: 25px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
}

.title {
  text-align: center;
  margin-bottom: 25px;
  color: #1e3a8a;
}

.days {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  justify-content: center;
  margin-bottom: 30px;
}

.day-btn {
  border: none;
  padding: 12px 20px;
  border-radius: 12px;
  background: #e0f2fe;
  color: #0369a1;
  cursor: pointer;
  transition: 0.3s;
  font-weight: bold;
}

.day-btn:hover {
  background: #bae6fd;
}

.active {
  background: #2563eb;
  color: white;
}

.schedule h2 {
  margin-bottom: 20px;
  color: #1e40af;
}

.activity {
  background: #f8fafc;
  border-left: 6px solid #2563eb;
  padding: 18px;
  border-radius: 14px;
  margin-bottom: 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: 0.3s;
}

.activity:hover {
  transform: translateY(-3px);
  background: #eff6ff;
}

.subject {
  font-size: 18px;
  font-weight: bold;
  color: #0f172a;
}

.teacher {
  color: #64748b;
  margin-top: 5px;
}

.time {
  background: #dbeafe;
  padding: 8px 14px;
  border-radius: 10px;
  color: #1d4ed8;
  font-weight: bold;
}
</style>