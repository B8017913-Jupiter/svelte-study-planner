<script>
  import { onMount } from 'svelte';

  let newTask = $state('');
  let tasks = $state([]);

  onMount(() => {
    const savedTasks = localStorage.getItem('tasks');

    if (savedTasks) {
      tasks = JSON.parse(savedTasks);
    }
  });

  function saveTasks() {
    localStorage.setItem('tasks', JSON.stringify(tasks));
  }

  function addTask() {
    if (newTask.trim() === '') return;

    tasks.push({
      id: Date.now(),
      text: newTask,
      completed: false
    });

    newTask = '';
    saveTasks();
  }

  function toggleTask(id) {
    const task = tasks.find((t) => t.id === id);

    if (task) {
      task.completed = !task.completed;
      saveTasks();
    }
  }

  function deleteTask(id) {
    tasks = tasks.filter((task) => task.id !== id);
    saveTasks();
  }
</script>

<main class="container">
  <h1>Svelte Study Planner</h1>
  <p>A simple todo app built with SvelteKit and localStorage</p>

  <div class="form">
    <input
      bind:value={newTask}
      placeholder="Enter a new task..."
      onkeydown={(e) => e.key === 'Enter' && addTask()}
    />

    <button onclick={addTask}>Add Task</button>
  </div>

  {#if tasks.length === 0}
    <p class="empty">No tasks yet. Add your first task!</p>
  {:else}
    <ul>
      {#each tasks as task}
        <li class:completed={task.completed}>
          <span onclick={() => toggleTask(task.id)}>
            {task.text}
          </span>

          <button onclick={() => deleteTask(task.id)}>Delete</button>
        </li>
      {/each}
    </ul>
  {/if}
</main>

<style>
  .container {
    max-width: 600px;
    margin: 60px auto;
    padding: 24px;
    font-family: Arial, sans-serif;
  }

  h1 {
    text-align: center;
  }

  p {
    text-align: center;
    color: #666;
  }

  .form {
    display: flex;
    gap: 10px;
    margin-bottom: 24px;
  }

  input {
    flex: 1;
    padding: 12px;
    font-size: 16px;
  }

  button {
    padding: 10px 14px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
  }

  .form button {
    background-color: #ff3e00;
    color: white;
  }

  ul {
    list-style: none;
    padding: 0;
  }

  li {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #f3f3f3;
    margin-bottom: 10px;
    padding: 14px;
    border-radius: 8px;
  }

  li span {
    cursor: pointer;
  }

  li.completed span {
    text-decoration: line-through;
    color: #999;
  }

  .empty {
    color: #999;
  }
</style>