<template>
  <div class="app-shell">
    <header class="app-header">
      <h1 class="app-title">Task Manager</h1>
      <p class="app-subtitle">Stay organized with your daily tasks</p>
    </header>

    <main class="app-main">
      <!-- New task form -->
      <section class="card">
        <h2 class="section-title">Add a new task</h2>
        <form class="task-form" @submit.prevent="addTask">
          <div class="field-group">
            <label class="field-label" for="task-title">Title</label>
            <input
              id="task-title"
              v-model="newTaskTitle"
              type="text"
              class="input"
              placeholder="e.g. Write project report"
              required
            />
          </div>

          <div class="field-group">
            <label class="field-label" for="task-desc">Description (optional)</label>
            <textarea
              id="task-desc"
              v-model="newTaskDescription"
              class="input textarea"
              placeholder="Add more details if you like"
            ></textarea>
          </div>

          <div class="form-footer">
            <button type="submit" class="btn primary">Add task</button>
          </div>
        </form>
      </section>

      <!-- Filters and stats -->
      <section class="toolbar">
        <div class="filters">
          <button
            class="chip"
            :class="{ active: filter === 'all' }"
            @click="filter = 'all'"
          >
            All ({{ tasks.length }})
          </button>
          <button
            class="chip"
            :class="{ active: filter === 'active' }"
            @click="filter = 'active'"
          >
            Active ({{ activeCount }})
          </button>
          <button
            class="chip"
            :class="{ active: filter === 'completed' }"
            @click="filter = 'completed'"
          >
            Completed ({{ completedCount }})
          </button>
        </div>
      </section>

      <!-- Task list -->
      <section class="card">
        <div class="card-header">
          <h2 class="section-title">Your tasks</h2>
          <button
            v-if="tasks.length && completedCount"
            class="btn ghost small"
            @click="clearCompleted"
          >
            Clear completed
          </button>
        </div>

        <p v-if="!filteredTasks.length" class="empty-state">
          No tasks to show. Add one above!
        </p>

        <ul v-else class="task-list">
          <li
            v-for="task in filteredTasks"
            :key="task.id"
            class="task-item"
            :class="{ done: task.completed }"
          >
            <div class="task-main">
              <label class="checkbox-wrapper">
                <input
                  type="checkbox"
                  v-model="task.completed"
                />
                <span class="checkbox-custom"></span>
              </label>

              <div class="task-content">
                <input
                  v-model="task.title"
                  class="task-title-input"
                  :class="{ 'task-title-done': task.completed }"
                />
                <textarea
                  v-model="task.description"
                  class="task-desc-input"
                  placeholder="Add description"
                ></textarea>
              </div>
            </div>

            <button
              class="icon-button danger"
              title="Delete task"
              @click="deleteTask(task.id)"
            >
              ✕
            </button>
          </li>
        </ul>
      </section>
    </main>

    <footer class="app-footer">
      <span>{{ activeCount }} task(s) remaining</span>
    </footer>
  </div>
</template>

<script setup>
import { computed, reactive, ref } from 'vue';

const newTaskTitle = ref('');
const newTaskDescription = ref('');
const filter = ref('all');

const tasks = reactive([]);

const addTask = () => {
  const title = newTaskTitle.value.trim();
  const description = newTaskDescription.value.trim();

  if (!title) return;

  tasks.push({
    id: Date.now(),
    title,
    description,
    completed: false
  });

  newTaskTitle.value = '';
  newTaskDescription.value = '';
};

const deleteTask = (id) => {
  const index = tasks.findIndex((t) => t.id === id);
  if (index !== -1) {
    tasks.splice(index, 1);
  }
};

const clearCompleted = () => {
  for (let i = tasks.length - 1; i >= 0; i -= 1) {
    if (tasks[i].completed) {
      tasks.splice(i, 1);
    }
  }
};

const activeCount = computed(() => tasks.filter((t) => !t.completed).length);
const completedCount = computed(() => tasks.filter((t) => t.completed).length);

const filteredTasks = computed(() => {
  if (filter.value === 'active') {
    return tasks.filter((t) => !t.completed);
  }
  if (filter.value === 'completed') {
    return tasks.filter((t) => t.completed);
  }
  return tasks;
});
</script>

