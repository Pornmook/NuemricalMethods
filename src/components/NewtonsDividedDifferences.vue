<template>
    <div class="newtons-divided-differences-container">
      <h2>Interpolation Methods</h2>
      <div class="newtons-content">
        <form @submit.prevent="generatePoints" class="newtons-form">
          <label>
            Number of Points: 
            <input v-model.number="numPoints" type="number" min="2" required />
          </label>
          <button type="submit">Create Points</button>
        </form>
  
        <form v-if="points.length" @submit.prevent="setInterpolationPoints" class="newtons-form">
          <h3>Input Points</h3>
          <label v-for="(point, index) in points" :key="index">
            Point {{ index + 1 }}: 
            <input v-model.number="point.x" type="number" placeholder="x" required />
            <input v-model.number="point.y" type="number" placeholder="y" required />
          </label>
          <button type="submit">Set Points</button>
        </form>
  
        <div v-if="interpolationIndices.length" class="interpolation-methods">
          <form @submit.prevent="calculateInterpolations" class="newtons-form">
            <h3>Select Points for Interpolation:</h3>
            <label>
              Use Points (comma separated indices, e.g., 1,2): 
              <input v-model="usePoints" type="text" placeholder="e.g., 1,3" required />
            </label>
            <button type="submit">Calculate Interpolations</button>
          </form>
  
          <div v-if="linearInterpolation !== null" class="interpolation-result">
            <h3>Linear Interpolation: {{ linearInterpolation }}</h3>
          </div>
          <div v-if="quadraticInterpolation !== null" class="interpolation-result">
            <h3>Quadratic Interpolation: {{ quadraticInterpolation }}</h3>
          </div>
          <div v-if="polynomialInterpolation !== null" class="interpolation-result">
            <h3>Polynomial Interpolation: {{ polynomialInterpolation }}</h3>
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <script>
  export default {
    data() {
      return {
        numPoints: 2,
        points: [],
        usePoints: '',
        linearInterpolation: null,
        quadraticInterpolation: null,
        polynomialInterpolation: null,
        interpolationIndices: []
      };
    },
    methods: {
      generatePoints() {
        this.points = Array.from({ length: this.numPoints }, () => ({ x: null, y: null }));
      },
      setInterpolationPoints() {
        this.interpolationIndices = this.points.map((_, index) => index);
      },
      calculateInterpolations() {
        const selectedIndices = this.usePoints.split(',').map(index => parseInt(index.trim()) - 1).filter(i => !isNaN(i) && i >= 0 && i < this.points.length);
        
        if (selectedIndices.length < 2) {
          alert("At least 2 points are required for interpolation.");
          return;
        }
  
        this.linearInterpolation = this.calculateLinearInterpolation(selectedIndices);
        this.quadraticInterpolation = this.calculateQuadraticInterpolation(selectedIndices);
        this.polynomialInterpolation = this.calculatePolynomialInterpolation(selectedIndices);
      },
      calculateLinearInterpolation(indices) {
        if (indices.length < 2) return null;
  
        const p0 = this.points[indices[0]];
        const p1 = this.points[indices[1]];
        return (p1.y - p0.y) / (p1.x - p0.x);
      },
      calculateQuadraticInterpolation(indices) {
        if (indices.length < 3) return null;
  
        const [p0, p1, p2] = indices.map(i => this.points[i]);
        const a = (p0.y * (p1.x - p2.x) + p1.y * (p2.x - p0.x) + p2.y * (p0.x - p1.x)) /
                  ((p0.x - p1.x) * (p0.x - p2.x) * (p1.x - p2.x));
        const b = (p0.y * (p1.x - p2.x) * (p2.x + p0.x) +
                    p1.y * (p2.x - p0.x) * (p0.x + p1.x) +
                    p2.y * (p0.x - p1.x) * (p1.x + p2.x)) /
                    ((p0.x - p1.x) * (p0.x - p2.x) * (p1.x - p2.x));
        const c = (p0.y * (p1.x * p2.x) * (p2.x - p0.x) +
                    p1.y * (p2.x * p0.x) * (p0.x - p1.x) +
                    p2.y * (p0.x * p1.x) * (p1.x - p2.x)) /
                    ((p0.x - p1.x) * (p0.x - p2.x) * (p1.x - p2.x));
        return { a, b, c };
      },
      calculatePolynomialInterpolation(indices) {
        const n = indices.length;
        const dividedDiffs = Array(n).fill(0).map(() => Array(n).fill(0));
  
        for (let i = 0; i < n; i++) {
          dividedDiffs[i][0] = this.points[indices[i]].y;
        }
  
        for (let j = 1; j < n; j++) {
          for (let i = 0; i < n - j; i++) {
            dividedDiffs[i][j] = (dividedDiffs[i + 1][j - 1] - dividedDiffs[i][j - 1]) / (this.points[indices[i + j]].x - this.points[indices[i]].x);
          }
        }
  
        let polynomial = '';
        for (let i = 0; i < n; i++) {
          let term = dividedDiffs[0][i];
          polynomial += `(${term})`;
          for (let j = 0; j < i; j++) {
            term += `*(x - ${this.points[indices[j]].x})`;
          }
          if (i < n - 1) {
            polynomial += ' + ';
          }
        }
        return polynomial;
      }
    }
  }
  </script>
  
  <style scoped>
  .newtons-divided-differences-container {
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
  color: #333;
  margin-bottom: 20px;
  text-transform: uppercase;
  letter-spacing: 1px;
  background: -webkit-linear-gradient(#007bff, #0056b3);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
  
  .newtons-content {
    display: flex;
    flex-direction: column;
  }
  
  .newtons-form {
    display: flex;
    flex-direction: column;
    gap: 15px;
  }
  
  label {
    font-weight: 600;
    color: #555;
  }
  
  input[type="number"], input[type="text"] {
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 5px;
    font-size: 14px;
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
  
  .interpolation-result {
    margin-top: 20px;
    font-weight: bold;
    color: #333;
  }
  </style>
  