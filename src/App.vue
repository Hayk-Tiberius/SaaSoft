<script setup lang="ts">
import { ref } from 'vue'

const buttons = ref<number[]>([])
const authType = ref<'local' | 'ldap'>('local')

const addButton = () => {
  buttons.value.push(buttons.value.length + 1)
}

const delButton = () => {
  buttons.value.pop(buttons.value.length)
}
</script>

<template>
  <div style="padding: 20px">
    <button v-on:click="addButton">+</button>

    <div style="margin-top: 10px">
      <form v-for="num in buttons" :key="num" style="margin-bottom: 10px">
        <input maxlength="50" />
        <select v-model="authType">
          <option value="local">Локальная</option>
          <option value="ldap">LDAP</option>
        </select>
        <input required maxlength="100" />
        <input type="password" required maxlength="100" v-show="authType === 'local'" />
        <button v-on:click="delButton">-</button>
      </form>
    </div>
  </div>
</template>
