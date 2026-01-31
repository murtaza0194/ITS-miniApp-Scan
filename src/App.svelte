<script>
  import Login from "./lib/Login.svelte";
  import Dashboard from "./lib/Dashboard.svelte";
  import Payment from "./lib/Payment.svelte";
  import { onMount } from "svelte";

  let step = "LOGIN"; // LOGIN, DASHBOARD, PAYMENT
  let userToken = "";
  let authCode = "";
  let scanResult = null;

  function handleLoginSuccess(data) {
    userToken = data.token;
    authCode = data.authCode;
    step = "DASHBOARD";
  }

  function handleScanSuccess(result) {
    scanResult = result;
    step = "PAYMENT";
  }

  function handleBack() {
    if (step === "PAYMENT") step = "DASHBOARD";
    else if (step === "DASHBOARD") step = "LOGIN";
  }
</script>

<main class="max-w-md mx-auto min-h-screen p-6 flex flex-col">
  {#if step === "LOGIN"}
    <Login on:success={(e) => handleLoginSuccess(e.detail)} />
  {:else if step === "DASHBOARD"}
    <Dashboard
      on:scan={(e) => handleScanSuccess(e.detail)}
      on:logout={() => (step = "LOGIN")}
    />
  {:else if step === "PAYMENT"}
    <Payment
      {userToken}
      {scanResult}
      on:back={handleBack}
      on:success={() => (step = "DASHBOARD")}
    />
  {/if}
</main>

<style>
  :global(.fade-in) {
    animation: fadeIn 0.5s ease-out forwards;
  }

  @keyframes fadeIn {
    from {
      opacity: 0;
      transform: translateY(10px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
</style>
