<template>
  <div id="app">
    <header class="header">
      <h1>Numerical Methods</h1>
      <nav class="menu">
        <div class="menu-item" @mouseover="showSubmenu('roots')" @mouseleave="hideSubmenu">
          <h2>Roots of Equations</h2>
          <div v-if="subMenu === 'roots'" class="submenu">
            <span @click="selectedMethod = 'bisection'" class="submenu-link">Bisection</span>
            <span @click="selectedMethod = 'falsePosition'" class="submenu-link">False-Position</span>
            <span @click="selectedMethod = 'onePointIteration'" class="submenu-link">One-Point Iteration</span>
            <span @click="selectedMethod = 'newtonRaphson'" class="submenu-link">Newton-Raphson</span>
          </div>
        </div>

        <div class="menu-item" @mouseover="showSubmenu('linear')" @mouseleave="hideSubmenu">
          <h2>Linear Algebraic Equations</h2>
          <div v-if="subMenu === 'linear'" class="submenu">
            <span @click="selectedMethod = 'cramersRule'" class="submenu-link">Cramer's Rule</span>
          </div>
        </div>

        <div class="menu-item" @mouseover="showSubmenu('interpolation')" @mouseleave="hideSubmenu">
          <h2>Interpolation</h2>
          <div v-if="subMenu === 'interpolation'" class="submenu">
            <span @click="selectedMethod = 'newtonsDividedDifferences'" class="submenu-link">Newton's Divided Differences</span>
          </div>
        </div>

        <div class="menu-item" @mouseover="showSubmenu('leastSquares')" @mouseleave="hideSubmenu">
          <h2>Least-Squares Regression</h2>
          <div v-if="subMenu === 'leastSquares'" class="submenu">
            <span @click="selectedMethod = 'leastSquares'" class="submenu-link">Least-Squares Regression</span>
          </div>
        </div>

        <div class="menu-item" @mouseover="showSubmenu('integration')" @mouseleave="hideSubmenu">
          <h2>Integration</h2>
          <div v-if="subMenu === 'integration'" class="submenu">
            <span @click="selectedMethod = 'simpsonsRule'" class="submenu-link">Simpson's Rule</span>
          </div>
        </div>
      </nav>
    </header>

    <main>
      <div class="method-container">
        <BisectionMethod v-if="selectedMethod === 'bisection'" />
        <FalsePositionMethod v-if="selectedMethod === 'falsePosition'" />
        <OnePointIterationMethod v-if="selectedMethod === 'onePointIteration'" />
        <NewtonRaphsonMethod v-if="selectedMethod === 'newtonRaphson'" />
        <CramersRule v-if="selectedMethod === 'cramersRule'" />
        <NewtonsDividedDifferences v-if="selectedMethod === 'newtonsDividedDifferences'" />
        <LeastSquaresRegression v-if="selectedMethod === 'leastSquares'" />
        <SimpsonsRule v-if="selectedMethod === 'simpsonsRule'" />
      </div>
    </main>
  </div>
</template>

<script>
import BisectionMethod from './components/BisectionMethod.vue';
import FalsePositionMethod from './components/FalsePositionMethod.vue';
import OnePointIterationMethod from './components/OnePointIterationMethod.vue';
import NewtonRaphsonMethod from './components/NewtonRaphsonMethod.vue';
import CramersRule from './components/CramersRule.vue';
import NewtonsDividedDifferences from './components/NewtonsDividedDifferences.vue';
import LeastSquaresRegression from './components/LeastSquaresRegression.vue';
import SimpsonsRule from './components/SimpsonsRule.vue';

export default {
  components: {
    BisectionMethod,
    FalsePositionMethod,
    OnePointIterationMethod,
    NewtonRaphsonMethod,
    CramersRule,
    NewtonsDividedDifferences,
    LeastSquaresRegression,
    SimpsonsRule,
  },
  data() {
    return {
      selectedMethod: '',
      subMenu: null,
    };
  },
  methods: {
    showSubmenu(menu) {
      this.subMenu = menu;
    },
    hideSubmenu() {
      this.subMenu = null;
    },
  },
};
</script>

<style>
#app {
  text-align: center;
  font-family: Avenir, Helvetica, Arial, sans-serif;
  background-color: #f7f9fc;
  min-height: 100vh;
  padding: 20px;
}

.header {
  background-color: #007bff;
  color: white;
  padding: 20px;
}

h1 {
  margin: 0 0 10px;
  font-size: 2.5em;
}

.menu {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
}

.menu-item {
  position: relative;
  margin: 0 15px;
}

h2 {
  color: white;
  font-size: 1.2em;
  cursor: pointer;
  transition: color 0.3s;
}

h2:hover {
  color: #e0e0e0;
}

.submenu {
  display: flex;
  flex-direction: column;
  position: absolute;
  top: 100%;
  left: 0;
  background-color: #fff;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  border-radius: 5px;
  z-index: 1;
  padding: 10px 0;
}

.submenu-link {
  padding: 10px 20px;
  font-size: 16px;
  color: #007bff;
  cursor: pointer;
  text-align: left;
  transition: background-color 0.3s;
}

.submenu-link:hover {
  background-color: #f1f1f1;
}

main {
  padding: 20px;
}

.method-container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  background-color: #fff;
  border-radius: 10px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}
</style>
