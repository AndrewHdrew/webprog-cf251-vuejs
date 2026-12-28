<template>
  <div class="food">
    <h2>{{ name }}</h2>
    <p>{{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: 'Mangoes',
      message: 'I like mangoes'
    }
  }
}
</script>

<style scoped>
  .food {
    display: inline-block;
    border: dashed black 1px;
    margin: 10px;
    padding: 10px;
    background-color: yellow;
  }
</style>
