<template>
  <div class="container">
    <h1>Panel de Control</h1>

    <!-- RELOJ -->
    <div class="card">
      <h2>Hora actual</h2>
      <p>{{ currentTime }}</p>
    </div>

    <!-- TIEMPO -->
    <div class="card">
      <h2>Tiempo</h2>
      <p>Soleado - 24°C</p>
    </div>

    <!-- NOTAS -->
    <div class="card">
      <h2>Notas</h2>

      <input v-model="newNote" type="text" placeholder="Escribe una nota" />

      <button @click="addNote">Añadir</button>

      <!-- MENSAJE ERROR -->
      <p v-if="errorMessage" class="error">
        {{ errorMessage }}
      </p>

      <ul>
        <li v-for="(note, index) in notes" :key="index">
          <div>
            <strong>{{ note.text }}</strong>
            <br />
            <small>{{ note.time }}</small>
          </div>

          <button @click="deleteNote(index)">Eliminar</button>
        </li>
      </ul>

      <p>Total de notas: {{ notes.length }}</p>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent, ref, onMounted, onUnmounted } from 'vue'

interface Note {
  text: string
  time: string
}

export default defineComponent({
  name: 'App',

  setup() {
    // RELOJ
    const currentTime = ref('')

    const updateClock = () => {
      currentTime.value = new Date().toLocaleTimeString()
    }

    let interval: number

    onMounted(() => {
      updateClock()
      interval = setInterval(updateClock, 1000)
    })

    onUnmounted(() => {
      clearInterval(interval)
    })

    // NOTAS
    const newNote = ref('')
    const notes = ref<Note[]>([])
    const errorMessage = ref('')

    const addNote = () => {
      // VALIDACIÓN
      if (newNote.value.trim() === '') {
        errorMessage.value = 'La nota no puede estar vacía'
        return
      }

      // LIMPIAR ERROR
      errorMessage.value = ''

      notes.value.push({
        text: newNote.value,
        time: new Date().toLocaleTimeString(),
      })

      newNote.value = ''
    }

    const deleteNote = (index: number) => {
      notes.value.splice(index, 1)
    }

    return {
      currentTime,
      newNote,
      notes,
      errorMessage,
      addNote,
      deleteNote,
    }
  },
})
</script>

<style scoped>
.container {
  width: 600px;
  margin: 30px auto;
  font-family: Arial, sans-serif;
}

.card {
  border: 1px solid #ccc;
  padding: 20px;
  margin-bottom: 20px;
  border-radius: 8px;
  background-color: #f9f9f9;
}

input {
  padding: 6px;
  margin-right: 10px;
  width: 70%;
}

button {
  padding: 6px 12px;
  cursor: pointer;
}

.error {
  color: red;
  margin-top: 10px;
  font-size: 14px;
}

ul {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #ddd;
  padding: 10px 0;
}
</style>
