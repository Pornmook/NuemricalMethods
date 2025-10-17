<template>
    <div class="newton-container">
      <h2>Newton-Raphson Method</h2>
      <form @submit.prevent="calculateRoot" class="newton-form">
        <label>Function: 
          <input v-model="functionInput" placeholder="e.g., x^3 - x - 2" />
        </label>
        <label>Initial Guess: 
          <input v-model.number="initialGuess" type="number" />
        </label>
        <label>Tolerance: 
          <input v-model.number="tolerance" type="number" />
        </label>
        
        <p v-if="root" class="result">Root: {{ root }}</p>
  
        <button type="submit">Calculate Root</button>
        <button type="button" @click="clearForm" class="clear-button">Clear</button>
      </form>
    </div>
  </template>
  
  <script>
  import { evaluate, derivative } from 'mathjs'
  
  export default {
    data() {
      return {
        functionInput: 'x^3 - x - 2',
        initialGuess: 1,
        tolerance: 0,
        root: null
      }
    },
    methods: {
      calculateRoot() {
        let x = this.initialGuess
        const fn = x => evaluate(this.functionInput, { x })
        const fnDerivative = x => derivative(this.functionInput, 'x').evaluate({ x })
        while (Math.abs(fn(x)) > this.tolerance) {
          x = x - fn(x) / fnDerivative(x)
        }
        this.root = x
      },
      clearForm() {
        this.functionInput = null;
        this.initialGuess = null;
        this.tolerance = null;
        this.root = null;
      }
    }
  }
  </script>
  
  <style scoped>
  .newton-container {
    max-width: 400px;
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
  color: #333;
  margin-bottom: 20px;
  text-transform: uppercase;
  letter-spacing: 1px;
  background: -webkit-linear-gradient(#007bff, #0056b3);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
  
  .newton-form {
    display: flex;
    flex-direction: column;
    gap: 15px;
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
  
  button {
    padding: 12px;
    font-size: 16px;
    color: #fff;
    background-color: #007bff;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    transition: background-color 0.3s ease;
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
  </style>
  