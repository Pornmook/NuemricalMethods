<template>
    <div class="cramers-container">
      <h2>Cramer's Rule</h2>
      <p>Enter the coefficients for each equation in the form:</p>
  
      <div class="equations">
        <p>3x + 2y - z = 1</p>
        <p>2x - 2y + 4z = -2</p>
        <p>-x + 0.5y - z = 0</p>
      </div>
  
      <div class="matrix">
        <div class="row">
          <input v-model.number="a1" type="number" />
          <input v-model.number="b1" type="number" />
          <input v-model.number="c1" type="number" />
          <span>=</span>
          <input v-model.number="d1" type="number" />
        </div>
        <div class="row">
          <input v-model.number="a2" type="number" />
          <input v-model.number="b2" type="number" />
          <input v-model.number="c2" type="number" />
          <span>=</span>
          <input v-model.number="d2" type="number" />
        </div>
        <div class="row">
          <input v-model.number="a3" type="number" />
          <input v-model.number="b3" type="number" />
          <input v-model.number="c3" type="number" />
          <span>=</span>
          <input v-model.number="d3" type="number" />
        </div>
      </div>
  
      <p v-if="solution" class="result">Solution: x = {{ solution.x }}, y = {{ solution.y }}, z = {{ solution.z }}</p>
  
      <button @click="calculateSolution" class="calculate-button">Calculate</button>
      <button @click="clearForm" class="clear-button">Clear</button>
    </div>
  </template>
  
  <script>
  export default {
    data() {
      return {
        a1: 3, b1: 2, c1: -1, d1: 1,
        a2: 2, b2: -2, c2: 4, d2: -2,
        a3: -1, b3: 0.5, c3: -1, d3: 0,
        solution: null
      }
    },
    methods: {
      calculateSolution() {
        const { a1, b1, c1, d1, a2, b2, c2, d2, a3, b3, c3, d3 } = this;
  
        const D = a1 * (b2 * c3 - c2 * b3) - b1 * (a2 * c3 - c2 * a3) + c1 * (a2 * b3 - b2 * a3);
        
        const D_x = d1 * (b2 * c3 - c2 * b3) - b1 * (d2 * c3 - c2 * d3) + c1 * (d2 * b3 - b2 * d3);
        const D_y = a1 * (d2 * c3 - c2 * d3) - d1 * (a2 * c3 - c2 * a3) + c1 * (a2 * d3 - b2 * d2);
        const D_z = a1 * (b2 * d3 - d2 * b3) - b1 * (a2 * d3 - d2 * a3) + d1 * (a2 * b3 - b2 * a3);
  
        const x = (D_x / D).toFixed(6);
        const y = (D_y / D).toFixed(6);
        const z = (D_z / D).toFixed(6);
  
        this.solution = { x, y, z };
      },
      clearForm() {
        this.a1 = null; this.b1 = null; this.c1 = null; this.d1 = null;
        this.a2 = null; this.b2 = null; this.c2 = null; this.d2 = null;
        this.a3 = null; this.b3 = null; this.c3 = null; this.d3 = null;
        this.solution = null;
      }
    }
  }
  </script>
  
  <style scoped>
  .cramers-container {
      max-width: 90vw;
      margin: 30px auto;
      padding: 20px;
      border: 1px solid #e0e0e0;
      border-radius: 10px;
      background-color: #ffffff;
      box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
      text-align: center;
      overflow: auto;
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
  
  .equations {
      margin-bottom: 20px;
      font-size: 18px;
      font-weight: bold;
  }
  
  .matrix {
      display: flex;
      flex-direction: column;
      gap: 15px;
      margin: 20px 0;
  }
  
  .row {
      display: grid;
      grid-template-columns: repeat(3, 1fr) auto 1fr;
      gap: 10px;
      align-items: center;
  }
  
  input[type="number"] {
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
      font-size: 14px;
      text-align: center;
      width: 100%;
      box-sizing: border-box;
  }
  
  .calculate-button, .clear-button {
      padding: 12px 20px;
      font-size: 16px;
      color: #fff;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      transition: background-color 0.3s ease, transform 0.2s ease;
  }
  
  .calculate-button {
      background-color: #007bff;
  }
  
  .clear-button {
      background-color: #dc3545;
      margin-left: 10px;
  }
  
  .calculate-button:hover {
      background-color: #0056b3;
      transform: translateY(-2px);
  }
  
  .clear-button:hover {
      background-color: #c82333;
      transform: translateY(-2px);
  }
  
  .result {
      margin-top: 20px;
      font-weight: bold;
      color: #333;
      font-size: 18px;
  }
  </style>
  