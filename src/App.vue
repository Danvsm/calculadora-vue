<script setup>
import { reactive, computed } from 'vue';
import 'bootstrap/dist/css/bootstrap.min.css'

const estado = reactive({
  numero1: 0,
  numero2: 0,
  operacao: 'somar'
});

const resultadoCalculado = computed(() => {
  const n1 = parseFloat(estado.numero1) || 0;
  const n2 = parseFloat(estado.numero2) || 0;

  switch (estado.operacao) {
    case 'somar':
      return n1 + n2;
    case 'subtrair':
      return n1 - n2;
    case 'multiplicar':
      return n1 * n2;
    case 'dividir':
      return n2 !== 0 ? n1 / n2 : 'Impossível dividir por 0';
    default:
      return 0;
  }
});
</script>

<template>
  <div class="wrapper d-flex align-items-center justify-content-center">
    <div class="calc-container p-4 p-md-5 text-center shadow">
      
      <header class="mb-4">
        <h1 class="calc-title mb-1">Calculadora</h1>
        <p class="calc-subtitle">Selecione a operação e os números</p>
      </header>

      <main>
        <div class="row g-3 align-items-center mb-4">
          <div class="col">
            <div class="form-floating">
              <input 
                type="number" 
                class="form-control custom-input" 
                id="num1"
                placeholder="0"
                v-model="estado.numero1"
              />
              <label for="num1">Número 1</label>
            </div>
          </div>

          <div class="col-auto">
            <select class="form-select custom-select" v-model="estado.operacao" aria-label="Operação">
              <option value="somar">+</option>
              <option value="subtrair">−</option>
              <option value="multiplicar">×</option>
              <option value="dividir">÷</option>
            </select>
          </div>

          <div class="col">
            <div class="form-floating">
              <input 
                type="number" 
                class="form-control custom-input" 
                id="num2"
                placeholder="0"
                v-model="estado.numero2"
              />
              <label for="num2">Número 2</label>
            </div>
          </div>
        </div>

        <section class="result-box d-flex flex-column align-items-center justify-content-center p-4">
          <span class="result-label text-uppercase tracking-wider">Resultado</span>
          <div class="result-value text-truncate w-100 mt-1" :class="{ 'fs-4 text-warning': typeof resultadoCalculado === 'string' }">
            {{ resultadoCalculado }}
          </div>
        </section>
      </main>

    </div>
  </div>
</template>

<style lang="scss" scoped>

.wrapper {
  min-height: 100vh;
  background: linear-gradient(135deg, #0f2027 0%, #203a43 50%, #2c5364 100%);
  padding: 20px;
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
}


.calc-container {
  background: rgba(255, 255, 255, 0.06);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 24px;
  width: 100%;
  max-width: 480px;
  color: #fff;
}


.calc-title {
  font-weight: 700;
  font-size: 2rem;
  letter-spacing: -0.5px;
  background: linear-gradient(45deg, #00f2fe 0%, #4facfe 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.calc-subtitle {
  color: #a0aec0;
  font-size: 0.9rem;
}


.custom-input {
  background-color: rgba(255, 255, 255, 0.08) !important;
  border: 1px solid rgba(255, 255, 255, 0.15) !important;
  color: #fff !important;
  font-size: 1.25rem !important;
  font-weight: 600;
  border-radius: 12px !important;
  transition: all 0.3s ease;

  &:focus {
    border-color: #00f2fe !important;
    box-shadow: 0 0 0 4px rgba(0, 242, 254, 0.25) !important;
  }
}


.form-floating > label {
  color: #a0aec0;
}
.form-floating > .form-control:focus ~ label,
.form-floating > .form-control:not(:placeholder-shown) ~ label {
  color: #00f2fe;
}

.custom-select {
  background-color: #00f2fe !important;
  border: none !important;
  color: #0f2027 !important;
  font-size: 1.5rem !important;
  font-weight: 700;
  border-radius: 12px !important;
  cursor: pointer;
  padding: 0.5rem 2rem 0.5rem 1rem !important;
  transition: transform 0.2s ease, box-shadow 0.3s ease;
  background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3e%3cpath fill='none' stroke='%230f2027' stroke-linecap='round' stroke-linejoin='round' stroke-width='2' d='m2 5 6 6 6-6'/%3e%3c/svg%3e") !important;

  &:focus {
    box-shadow: 0 0 0 4px rgba(0, 242, 254, 0.4) !important;
    transform: scale(1.05);
  }
}


.result-box {
  background: rgba(0, 0, 0, 0.25);
  border-radius: 16px;
  border-left: 4px solid #00f2fe;
  min-height: 100px;
}

.result-label {
  font-size: 0.75rem;
  font-weight: 700;
  color: #00f2fe;
  letter-spacing: 1.5px;
}

.result-value {
  font-size: 2.5rem;
  font-weight: 700;
  color: #ffffff;
  word-break: break-all;
}


input::-webkit-outer-spin-button,
input::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}
input[type=number] {
  -moz-appearance: textfield;
  appearance: textfield;
}
</style>