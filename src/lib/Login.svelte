<script>
    import { createEventDispatcher } from "svelte";
    const dispatch = createEventDispatcher();

    let loading = false;
    let error = "";

    function authenticate() {
        if (typeof my === "undefined") {
            alert("Please run this inside SuperQi MiniApp");
            return;
        }

        loading = true;
        error = "";

        my.getAuthCode({
            scopes: ["auth_base", "USER_ID"],
            success: (res) => {
                const authCode = res.authCode;

                fetch("https://its.mouamle.space/api/auth-with-superQi", {
                    method: "POST",
                    headers: {
                        "Content-Type": "application/json",
                    },
                    body: JSON.stringify({ token: authCode }),
                })
                    .then((res) => res.json())
                    .then((data) => {
                        if (data.token) {
                            dispatch("success", {
                                token: data.token,
                                authCode,
                            });
                            my.alert({ content: "Login successful" });
                        } else {
                            error = "Authentication failed";
                        }
                    })
                    .catch((err) => {
                        error = String(err);
                        my.alert({ content: "Error: " + error });
                    })
                    .finally(() => {
                        loading = false;
                    });
            },
            fail: (res) => {
                loading = false;
                error = "Failed to get auth code";
                console.error(res);
            },
        });
    }
</script>

<div class="flex-1 flex flex-col justify-center items-center gap-12 fade-in">
    <div class="text-center space-y-4">
        <div
            class="inline-block p-4 rounded-3xl bg-primary-500/10 border border-primary-500/20 mb-4"
        >
            <svg
                class="w-12 h-12 text-primary-500"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
            >
                <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="1.5"
                    d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"
                />
            </svg>
        </div>
        <h1 class="text-4xl font-bold font-display tracking-tight">
            ITS MiniApp
        </h1>
        <p class="text-slate-400 text-lg max-w-[280px] mx-auto">
            Seamless parking payments at your fingertips.
        </p>
    </div>

    <div class="w-full max-w-sm glass rounded-2xl p-6 space-y-6">
        <button
            class="bg-primary-600 hover:bg-primary-500 text-white px-6 py-4 rounded-xl font-semibold transition-all duration-300 active:scale-95 flex items-center justify-center gap-2 w-full text-lg"
            on:click={authenticate}
            disabled={loading}
        >
            {#if loading}
                <svg
                    class="animate-spin h-5 w-5 text-white"
                    xmlns="http://www.w3.org/2000/svg"
                    fill="none"
                    viewBox="0 0 24 24"
                >
                    <circle
                        class="opacity-25"
                        cx="12"
                        cy="12"
                        r="10"
                        stroke="currentColor"
                        stroke-width="4"
                    ></circle>
                    <path
                        class="opacity-75"
                        fill="currentColor"
                        d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
                    ></path>
                </svg>
                Authenticating...
            {:else}
                Login with SuperQi
            {/if}
        </button>

        {#if error}
            <p class="text-red-400 text-sm text-center">{error}</p>
        {/if}

        <div class="flex items-center gap-4 py-2">
            <div class="h-[1px] flex-1 bg-white/10"></div>
            <span
                class="text-xs text-white/30 uppercase tracking-widest font-semibold"
                >Security first</span
            >
            <div class="h-[1px] flex-1 bg-white/10"></div>
        </div>
    </div>
</div>
