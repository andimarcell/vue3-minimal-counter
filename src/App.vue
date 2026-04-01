<script setup>
import { ref } from 'vue';
// export default {
//   setup() {
    const count = ref(0);

    function increase() {
      count.value++;
    }
    function decrease() {
      count.value--;
    }

    // return {
    //   count,
    //   increase,
    //   decrease

    // };
//   },
// };

</script>

<template>
  <main>
    <h1>Counter</h1>
    <span id="value">{{ count }}</span>
    <div>
      <!-- x-disabled itu bisa di nyalain dengan mengubah x-=: -->
      <button @click="decrease" id="decrease"
        x-disabled="count <= 0"
       >
        -
      </button>
      <button @click="increase" id="increase" x-disabled="count >= 10">
        +
      </button>
    </div>
  </main>
</template>


<style scoped>
main {
  text-align: center;
  background-color: #333333;
  padding: 20px;
  border-radius: 8px;
}

#value {
  font-size: 50px;
}

button {
  font-size: 16px;
  margin: 0 5px;
  background-color: #555555;
  color: #ffffff;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
  border-radius: 4px;
}

button:hover {
  background-color: #777777;
}

button:active {
  animation: pulse 0.7s linear;
}

@keyframes pulse {
  0% {
    transform: scale(1);
  }

  50% {
    transform: scale(1.2);
  }

  100% {
    transform: scale(1);
  }
}
</style>