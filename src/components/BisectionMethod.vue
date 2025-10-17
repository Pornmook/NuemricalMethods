<template>
    <div class="bisection-container">
      <h2>Bisection Method</h2>
      <div class="bisection-content">
        <form @submit.prevent="calculateRoot" class="bisection-form">
          <label>Function:
            <input v-model="functionInput" placeholder="e.g., x^3 - x - 2" />
          </label>
          <label>Lower Bound (Xl):
            <input v-model.number="Xl" type="number" />
          </label>
          <label>Upper Bound (Xr):
            <input v-model.number="Xr" type="number" />
          </label>
          <label>Error:
            <input v-model.number="error" type="number" step="0.001" />
          </label>
  
          <p v-if="root" class="result">Root: {{ root }}</p>
  
          <div class="button-container">
            <button type="submit">Calculate</button>
            <button type="button" @click="clearInputs" class="clear-button">Clear</button>
          </div>
        </form>
  
        <div v-if="iterations.length" class="iterations">
          <h3>Iterations:</h3>
          <ul>
            <li v-for="(iteration, index) in iterations" :key="index">
              Iteration {{ index + 1 }}: c = {{ iteration.c }}, Xl = {{ iteration.Xl }}, Xr = {{ iteration.Xr }}, Relative Error = {{ iteration.relativeError }}
            </li>
          </ul>
        </div>
      </div>
    </div>
  </template>
  
  <script>
  import { evaluate } from 'mathjs';
  
  export default {
    data() {
      return {
        functionInput: 'x^3 - x - 2',
        Xl: 1,
        Xr: 2,
        error: 0.01,
        root: null,
        iterations: [],
      };
    },
    methods: {
      calculateRoot() {
        let { Xl, Xr, error } = this;
        const fn = x => evaluate(this.functionInput, { x });
        let c = (Xl + Xr) / 2;
        this.iterations = [];
        let relativeError = Math.abs((Xr - Xl) / 2);
  
        while (relativeError > error) {
          c = (Xl + Xr) / 2;
          this.iterations.push({
            c: c.toFixed(5),
            Xl: Xl.toFixed(5),
            Xr: Xr.toFixed(5),
            relativeError: relativeError.toFixed(5),
          });
  
          if (fn(Xl) * fn(c) < 0) {
            Xr = c;
          } else {
            Xl = c;
          }
          relativeError = Math.abs((Xr - Xl) / 2);
        }
  
        this.root = c;
        this.iterations.push({
          c: c.toFixed(5),
          Xl: Xl.toFixed(5),
          Xr: Xr.toFixed(5),
          relativeError: relativeError.toFixed(5),
        });
      },
      clearInputs() {
        this.functionInput = null;
        this.Xl = null;
        this.Xr = null;
        this.error = null;
        this.root = null;
        this.iterations = [];
      },
    },
  };
  </script>
  
  <style scoped>
  .bisection-container {
    max-width: 800px;
    margin: 30px auto;
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 10px;
    background-color: #f9f9f9;
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
  }
  
  h2 {
  font-size: 28px;
  font-weight: bold;
  color: #333;
  margin-bottom: 20px;
  text-transform: uppercase;
  letter-spacing: 1px;
  background: -webkit-linear-gradient(#007bff, #0056b3);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
  
  .bisection-content {
    display: flex;
    justify-content: space-between;
  }
  
  .bisection-form {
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
  </style>
  