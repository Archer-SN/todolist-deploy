<script>
  import { onMount } from "svelte";

  const API_URL = window.ENV?.API_URL || "http://localhost:8080/api/todos";

  let todos = [];
  let newTodoTitle = "";
  let loading = false;
  let error = null;

  onMount(() => {
    fetchTodos();
  });

  async function fetchTodos() {
    loading = true;
    error = null;
    try {
      const response = await fetch(API_URL);
      if (!response.ok) throw new Error("Failed to fetch todos");
      todos = (await response.json()) || [];
    } catch (e) {
      error = e.message;
      console.error("Error fetching todos:", e);
    } finally {
      loading = false;
    }
  }

  async function addTodo() {
    if (!newTodoTitle.trim()) return;

    try {
      const response = await fetch(API_URL, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ title: newTodoTitle, completed: false }),
      });

      if (!response.ok) throw new Error("Failed to add todo");

      const newTodo = await response.json();
      todos = [newTodo, ...todos];
      newTodoTitle = "";
    } catch (e) {
      error = e.message;
      console.error("Error adding todo:", e);
    }
  }

  async function toggleTodo(todo) {
    try {
      const response = await fetch(`${API_URL}/${todo.id}`, {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ ...todo, completed: !todo.completed }),
      });

      if (!response.ok) throw new Error("Failed to update todo");

      todos = todos.map((t) =>
        t.id === todo.id ? { ...t, completed: !t.completed } : t
      );
    } catch (e) {
      error = e.message;
      console.error("Error toggling todo:", e);
    }
  }

  async function deleteTodo(id) {
    try {
      const response = await fetch(`${API_URL}/${id}`, {
        method: "DELETE",
      });

      if (!response.ok) throw new Error("Failed to delete todo");

      todos = todos.filter((t) => t.id !== id);
    } catch (e) {
      error = e.message;
      console.error("Error deleting todo:", e);
    }
  }

  function handleKeyPress(event) {
    if (event.key === "Enter") {
      addTodo();
    }
  }
</script>

<main>
  <div class="container">
    <h1>📝 Todo List</h1>

    {#if error}
      <div class="error">{error}</div>
    {/if}

    <div class="input-container">
      <input
        type="text"
        bind:value={newTodoTitle}
        on:keypress={handleKeyPress}
        placeholder="Add a new todo..."
        disabled={loading}
      />
      <button on:click={addTodo} disabled={loading || !newTodoTitle.trim()}>
        Add
      </button>
    </div>

    {#if loading && todos.length === 0}
      <p class="loading">Loading todos...</p>
    {:else if todos.length === 0}
      <p class="empty">No todos yet. Add one above!</p>
    {:else}
      <ul class="todo-list">
        {#each todos as todo (todo.id)}
          <li class="todo-item" class:completed={todo.completed}>
            <input
              type="checkbox"
              checked={todo.completed}
              on:change={() => toggleTodo(todo)}
            />
            <span class="todo-title">{todo.title}</span>
            <button class="delete-btn" on:click={() => deleteTodo(todo.id)}>
              🗑️
            </button>
          </li>
        {/each}
      </ul>
    {/if}

    <div class="stats">
      <span>{todos.filter((t) => !t.completed).length} active</span>
      <span>{todos.filter((t) => t.completed).length} completed</span>
    </div>
  </div>
</main>

<style>
  :global(body) {
    margin: 0;
    padding: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen,
      Ubuntu, Cantarell, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
  }

  main {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    padding: 20px;
  }

  .container {
    background: white;
    border-radius: 12px;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
    padding: 40px;
    width: 100%;
    max-width: 600px;
  }

  h1 {
    margin: 0 0 30px 0;
    color: #333;
    text-align: center;
    font-size: 2.5em;
  }

  .input-container {
    display: flex;
    gap: 10px;
    margin-bottom: 30px;
  }

  input[type="text"] {
    flex: 1;
    padding: 12px 16px;
    border: 2px solid #e0e0e0;
    border-radius: 8px;
    font-size: 16px;
    transition: border-color 0.3s;
  }

  input[type="text"]:focus {
    outline: none;
    border-color: #667eea;
  }

  button {
    padding: 12px 24px;
    background: #667eea;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.3s;
  }

  button:hover:not(:disabled) {
    background: #5568d3;
  }

  button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .todo-list {
    list-style: none;
    padding: 0;
    margin: 0 0 20px 0;
  }

  .todo-item {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 16px;
    background: #f8f9fa;
    border-radius: 8px;
    margin-bottom: 10px;
    transition: all 0.3s;
  }

  .todo-item:hover {
    background: #e9ecef;
    transform: translateX(4px);
  }

  .todo-item.completed {
    opacity: 0.6;
  }

  .todo-item.completed .todo-title {
    text-decoration: line-through;
    color: #999;
  }

  input[type="checkbox"] {
    width: 20px;
    height: 20px;
    cursor: pointer;
  }

  .todo-title {
    flex: 1;
    font-size: 16px;
    color: #333;
  }

  .delete-btn {
    padding: 8px 12px;
    background: #dc3545;
    font-size: 14px;
  }

  .delete-btn:hover {
    background: #c82333;
  }

  .stats {
    display: flex;
    justify-content: space-around;
    padding: 16px;
    background: #f8f9fa;
    border-radius: 8px;
    font-size: 14px;
    color: #666;
  }

  .error {
    padding: 12px;
    background: #f8d7da;
    color: #721c24;
    border-radius: 8px;
    margin-bottom: 20px;
  }

  .loading,
  .empty {
    text-align: center;
    color: #666;
    padding: 40px;
  }
</style>
