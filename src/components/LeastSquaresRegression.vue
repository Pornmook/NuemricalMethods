<template>
    <div class="least-squares-regression">
      <h2>Least-Squares Regression</h2>
      <label for="numPoints">Points:</label>
      <input
        type="number"
        id="numPoints"
        v-model.number="numPoints"
        min="1"
        required
      />
      <button @click="createTable">Submit</button>
  
      <div v-if="showTable">
        <h3>Data Points</h3>
        <table>
          <thead>
            <tr>
              <th>X</th>
              <th>Y</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(point, index) in dataPoints" :key="index">
              <td>
                <input
                  type="number"
                  v-model.number="point.x"
                  placeholder="X value"
                  required
                />
              </td>
              <td>
                <input
                  type="number"
                  v-model.number="point.y"
                  placeholder="Y value"
                  required
                />
              </td>
            </tr>
          </tbody>
        </table>
        <button @click="calculateRegression">Calculate Regression</button>
  
        <div v-if="result">
          <h4>Result:</h4>
          <p>Slope (m): {{ result.slope }}</p>
          <p>Y-Intercept (b): {{ result.intercept }}</p>
          <p>Equation: y = {{ result.slope }}x + {{ result.intercept }}</p>
        </div>
      </div>
    </div>
  </template>
  
  <script>
  export default {
    data() {
      return {
        numPoints: 0,
        dataPoints: [],
        showTable: false,
        result: null,
      };
    },
    methods: {
      createTable() {
        this.dataPoints = Array.from({ length: this.numPoints }, () => ({ x: 0, y: 0 }));
        this.showTable = true;
      },
      calculateRegression() {
        const n = this.dataPoints.length;
        const sumX = this.dataPoints.reduce((sum, point) => sum + point.x, 0);
        const sumY = this.dataPoints.reduce((sum, point) => sum + point.y, 0);
        const sumXY = this.dataPoints.reduce((sum, point) => sum + point.x * point.y, 0);
        const sumX2 = this.dataPoints.reduce((sum, point) => sum + point.x ** 2, 0);
  
        const slope = (n * sumXY - sumX * sumY) / (n * sumX2 - sumX ** 2);
        const intercept = (sumY - slope * sumX) / n;
  
        this.result = { slope, intercept };
      },
    },
  };
  </script>
  
  <style scoped>
  .least-squares-regression {
    margin: 20px;
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 8px;
    background-color: #ffffff;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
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
  
  label {
    font-size: 1.1em;
    margin-right: 10px;
    color: #555;
  }
  
  input[type="number"] {
    width: 60px;
    padding: 5px;
    border: 1px solid #ccc;
    border-radius: 4px;
    margin-right: 10px;
  }
  
  button {
    padding: 8px 15px;
    background-color: #007bff;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    transition: background-color 0.3s ease;
    font-size: 1em;
  }
  
  button:hover {
    background-color: #0056b3;
  }
  
  table {
    margin-top: 20px;
    width: 100%;
    border-collapse: collapse;
  }
  
  table th, table td {
    border: 1px solid #ddd;
    padding: 12px;
    text-align: center;
  }
  
  table th {
    background-color: #007bff;
    color: white;
  }
  
  table tr:nth-child(even) {
    background-color: #f2f2f2;
  }
  
  table tr:hover {
    background-color: #e9ecef;
  }
  
  .result {
    margin-top: 20px;
    padding: 10px;
    border: 1px solid #28a745;
    border-radius: 5px;
    background-color: #d4edda;
    color: #155724;
    font-weight: bold;
  }
  
  .result h4 {
    margin: 0;
  }
  </style>
  