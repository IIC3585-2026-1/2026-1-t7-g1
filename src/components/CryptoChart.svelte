<script>
  import { onMount } from "svelte";

  let crypto = "bitcoin";
  let price = 0;
  let loading = true;

  async function loadPrice() {
    loading = true;

    const response = await fetch(
      `https://api.coingecko.com/api/v3/simple/price?ids=${crypto}&vs_currencies=usd`
    );

    const data = await response.json();

    price = data[crypto].usd;
    loading = false;
  }

  function formatCryptoName(name) {
    return name.charAt(0).toUpperCase() + name.slice(1);
  }

  onMount(() => {
    loadPrice();

    const interval = setInterval(loadPrice, 5000);

    const handler = (event) => {
      crypto = event.detail;
      loadPrice();
    };

    window.addEventListener("crypto-changed", handler);

    return () => {
      clearInterval(interval);
      window.removeEventListener("crypto-changed", handler);
    };
  });
</script>

<div class="rounded-2xl bg-gradient-to-br from-slate-800 to-slate-900 p-6">
  <div class="flex items-center justify-between">
    <div>
      <p class="text-sm uppercase tracking-wider text-slate-400">
        Monitoreando
      </p>

      <h2 class="mt-1 text-3xl font-bold text-white">
        {formatCryptoName(crypto)}
      </h2>
    </div>

    <div class="text-4xl">
      📈
    </div>
  </div>

  <div class="mt-8">
    <p class="text-sm text-slate-400">
      Precio actual (USD)
    </p>

    {#if loading}
      <p class="mt-2 text-xl text-slate-300">
        Cargando...
      </p>
    {:else}
      <p class="mt-2 text-5xl font-bold text-green-400">
        ${price.toLocaleString()}
      </p>
    {/if}
  </div>

  <p class="mt-6 text-xs text-slate-500">
    Actualización automática cada 5 segundos
  </p>
</div>