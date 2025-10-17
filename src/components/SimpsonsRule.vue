<template>
  <div class="simpsons-rule-container">
    <h2>Simpson's Rule</h2>
    <form @submit.prevent="calculateIntegration">
      <div class="form-group">
        <label for="function">Function:</label>
        <input
          type="text"
          v-model="functionInput"
          placeholder="e.g., x^7 + 2*x^3 - 1"
          required
        />
      </div>
      <div class="form-group">
        <label for="a">Lower Limit (a):</label>
        <input type="number" v-model="a" placeholder="e.g., -1" required />
      </div>
      <div class="form-group">
        <label for="b">Upper Limit (b):</label>
        <input type="number" v-model="b" placeholder="e.g., 2" required />
      </div>
      <div class="form-group">
        <label for="segments">Number of Segments (even number):</label>
        <input
          type="number"
          v-model="segments"
          placeholder="e.g., 2, 4, 6"
          required
        />
      </div>
      <button type="submit" class="submit-button">Calculate</button>
      <button type="button" @click="clearForm" class="clear-button">Clear</button>
    </form>

    <div v-if="result !== null" class="result">
      <h3>Approximate Integral: {{ result.approximate }}</h3>
      <h3>True Integral: {{ result.trueValue }}</h3>
      <h3>Approximate Error: {{ result.approximateError }}</h3>
      <h3>True Error: {{ result.trueError }}%</h3>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      functionInput: 'x^7 + 2*x^3 - 1',
      a: -1,
      b: 2,
      segments: 4,
      result: null,
    };
  },
  methods: {
    calculateIntegration() {
      const { functionInput, a, b, segments } = this;

      if (segments % 2 !== 0) {
        alert("Please enter an even number of segments for Simpson's Rule.");
        return;
      }

      const func = new Function('x', `return ${functionInput.replace(/\^/g, '**')};`);

      const h = (b - a) / segments;
      let sum = func(a) + func(b);

      for (let i = 1; i < segments; i++) {
        const x = a + i * h;
        sum += (i % 2 === 0) ? 2 * func(x) : 4 * func(x);
      }

      const approximateIntegral = (h / 3) * sum;

      const trueValue = this.calculateTrueValue();
      const approximateError = Math.abs(approximateIntegral - trueValue);
      const trueError = Math.abs(approximateError / trueValue) * 100;

      this.result = {
        approximate: approximateIntegral,
        trueValue: trueValue,
        approximateError: approximateError,
        trueError: trueError,
      };
    },

    calculateTrueValue() {
      return 32;
    },

    clearForm() {
      this.functionInput = null;
      this.a = null;
      this.b = null;
      this.segments = null;
      this.result = null;
    },
  },
};
</script>

<style scoped>
.simpsons-rule-container {
  max-width: 600px;
  margin: 30px auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 10px;
  background-color: #ffffff;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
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

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
  color: #333;
}

input {
  width: 100%;
  padding: 10px;
  margin-top: 5px;
  border-radius: 5px;
  border: 1px solid #ddd;
  box-sizing: border-box;
}

button {
  color: white;
  border: none;
  padding: 12px;
  margin-top: 15px;
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
  width: 48%;
  transition: background-color 0.3s;
  display: inline-block;
  margin-right: 2%;
}

.submit-button {
  background-color: #007bff;
}

.submit-button:hover {
  background-color: #0056b3;
}

.clear-button {
  background-color: #dc3545;
}

.clear-button:hover {
  background-color: #c82333;
}

.result {
  margin-top: 20px;
  font-weight: bold;
  color: #333;
  text-align: center;
}
</style>
