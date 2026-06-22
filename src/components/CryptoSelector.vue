<script setup>
import { ref } from "vue";

const selected = ref("bitcoin");

function changeCrypto() {
  window.dispatchEvent(
    new CustomEvent("crypto-changed", {
      detail: selected.value,
    })
  );
}
</script>

<template>
  <div class="space-y-2">
    <label
      class="block text-sm font-medium text-slate-300"
      for="crypto"
    >
      Criptomoneda
    </label>

    <select
      id="crypto"
      v-model="selected"
      @change="changeCrypto"
      class="w-full rounded-xl border border-slate-700 bg-slate-800 px-4 py-3 text-white outline-none transition focus:border-yellow-400"
    >
      <option value="bitcoin">₿ Bitcoin</option>
      <option value="ethereum">Ξ Ethereum</option>
      <option value="solana">◎ Solana</option>
    </select>
  </div>
</template>