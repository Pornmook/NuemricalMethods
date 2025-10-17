<template>
    <div class="one-point-iteration-container">
      <h2>One-Point Iteration Method</h2>
      <div class="one-point-iteration-content">
        <form @submit.prevent="calculateRoot" class="one-point-iteration-form">
          <label>Function: 
            <input v-model="functionInput" placeholder="e.g., x + (4/x)" />
          </label>
          <label>Initial Guess (x0): 
            <input v-model.number="x0" type="number" />
          </label>
          <label>Error: 
            <input v-model.number="error" type="number" step="0.001" />
          </label>

          <p v-if="root !== null" class="result">Root: {{ root }}</p>
  
          <div class="button-container">
            <button type="submit" :disabled="loading">Calculate</button>
            <button type="button" @click="clearInputs" class="clear-button">Clear</button>
          </div>
        </form>

        <div v-if="iterations.length" class="iterations">
          <h3>Iterations:</h3>
          <ul>
            <li v-for="(iteration, index) in iterations" :key="index">
              Iteration {{ index + 1 }}: x = {{ iteration.x }}, Error = {{ iteration.error }}
            </li>
          </ul>
        </div>
      </div>
  
      <div v-if="loading" class="loading">Calculating...</div>
    </div>
  </template>
  
  <script>
  import { evaluate } from 'mathjs';
  
  export default {
    data() {
      return {
        functionInput: 'x + (4/x)',
        x0: 2,
        error: 0.5,
        root: null,
        iterations: [],
        loading: false,
      }
    },
    methods: {
      calculateRoot() {
        const fn = x => {
          try {
            return evaluate(this.functionInput, { x });
          } catch (err) {
            alert('Error evaluating function. Please check your input.');
            return null;
          }
        };
  
        this.iterations = [];
        this.loading = true;
  
        let x = this.x0;
        let relativeError = Infinity;
        const maxIterations = 100;
        let iterationCount = 0;
  
        while (relativeError > this.error && iterationCount < maxIterations) {
          const xNew = fn(x);
  
          relativeError = Math.abs(xNew - x);
          this.iterations.push({
            x: xNew.toFixed(5),
            error: relativeError.toFixed(5)
          });
  
          x = xNew;
          iterationCount++;
        }
  
        this.root = x.toFixed(5);
  
        if (iterationCount >= maxIterations) {
          alert('Maximum iterations reached without convergence. Please check the function and initial guess.');
        }
  
        this.loading = false;
      },
      clearInputs() {
        this.functionInput = null;
        this.x0 = null;
        this.error = null;
        this.root = null;
        this.iterations = [];
      }
    }
  }
  </script>
  
  <style scoped>
  .one-point-iteration-container {
    max-width: 800px;
    margin: 30px auto;
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 10px;
    background-color: #fff;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
  }
  
  h2 {
  font-size: 28px;
  font-weight: bold;
  margin-bottom: 20px;
  text-transform: uppercase;
  letter-spacing: 1px;
  background: -webkit-linear-gradient(#007bff, #0056b3);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  text-align: center;
}
  
  .one-point-iteration-content {
    display: flex;
    justify-content: space-between;
  }
  
  .one-point-iteration-form {
    display: flex;
    flex-direction: column;
    gap: 15px;
    flex: 1;
    min-width: 300px;
  }
  
  label {
    font-weight: 600;
    color: #555;
  }
  
  input[type="number"],
  input[type="text"] {
    width: 100%;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 5px;
    font-size: 14px;
    transition: border-color 0.3s ease;
  }
  
  input[type="number"]:focus,
  input[type="text"]:focus {
    border-color: #007bff;
    outline: none;
  }
  
  .button-container {
    display: flex;
    justify-content: space-between;
  }
  
  button {
    padding: 12px;
    font-size: 16px;
    color: #fff;
    background-color: #007bff;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    transition: background-color 0.3s ease;
    flex: 1;
    margin-right: 5px;
  }
  
  button:last-child {
    margin-right: 0;
  }
  
  button:hover {
    background-color: #0056b3;
  }
  
  .clear-button {
    background-color: #dc3545;
  }
  
  .clear-button:hover {
    background-color: #c82333;
  }
  
  .result {
    text-align: center;
    margin-top: 20px;
    font-weight: bold;
    color: #333;
    font-size: 18px;
  }
  
  .iterations {
    margin-left: 20px;
    flex: 1;
    min-width: 250px;
    display: flex;
    flex-direction: column;
  }
  
  .iterations h3 {
    margin-bottom: 10px;
    color: #333;
  }
  
  .iterations ul {
    list-style-type: none;
    padding: 0;
    flex: 1;
    overflow-y: auto;
  }
  
  .iterations li {
    background-color: #f8f9fa;
    border: 1px solid #ddd;
    border-radius: 5px;
    padding: 10px;
    margin-bottom: 5px;
  }
  
  .loading {
    text-align: center;
    font-weight: bold;
    color: #007bff;
    margin-top: 20px;
  }
  </style>
  