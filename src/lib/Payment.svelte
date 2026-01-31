<script>
    import { createEventDispatcher } from "svelte";
    const dispatch = createEventDispatcher();

    export let userToken;
    export let scanResult;

    let hours = 1;
    let pricePerHour = 1000;
    $: totalPrice = hours * pricePerHour;
    let loading = false;

    function pay() {
        if (typeof my === "undefined") {
            alert("Please run this inside SuperQi MiniApp");
            return;
        }

        loading = true;

        // According to user request, post to /api/payment with price
        // Note: The user snippet didn't specify price in body, but usually it's needed.
        // I'll follow the user's snippet structure first.
        fetch("https://its.mouamle.space/api/payment", {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
                Authorization: userToken,
            },
            // Maybe the backend expects the amount or hours
            body: JSON.stringify({
                spotId: scanResult.spotId,
                hours: hours,
                amount: totalPrice,
            }),
        })
            .then((res) => res.json())
            .then((data) => {
                if (data.url) {
                    my.tradePay({
                        paymentUrl: data.url,
                        success: (res) => {
                            my.alert({ content: "Payment successful" });
                            dispatch("success");
                        },
                        fail: (res) => {
                            my.alert({
                                content: "Payment failed at tradePay stage",
                            });
                        },
                    });
                } else {
                    my.alert({ content: "Failed to initiate payment" });
                }
            })
            .catch((err) => {
                my.alert({ content: "Payment failed: " + err });
            })
            .finally(() => {
                loading = false;
            });
    }
</script>

<div class="flex-1 flex flex-col gap-8 fade-in">
    <!-- Top Nav -->
    <div class="flex items-center gap-4">
        <button
            on:click={() => dispatch("back")}
            class="p-2 -ml-2 text-slate-400 hover:text-white transition-colors"
        >
            <svg
                class="w-6 h-6"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
            >
                <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M15 19l-7-7 7-7"
                />
            </svg>
        </button>
        <h1 class="text-xl font-bold font-display">Confirm Parking</h1>
    </div>

    <!-- Spot Card -->
    <div
        class="glass rounded-2xl p-6 flex items-center gap-4 bg-primary-500/5 border-primary-500/20"
    >
        <div
            class="w-14 h-14 rounded-2xl bg-primary-500/10 flex items-center justify-center border border-primary-500/20"
        >
            <svg
                class="w-8 h-8 text-primary-500"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
            >
                <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="1.5"
                    d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04M12 21a8.966 8.966 0 01-5.917-2.24L6 18c0-3.866 3.582-7 8-7s8 3.134 8 7l-.083.76A8.967 8.967 0 0112 21z"
                />
            </svg>
        </div>
        <div>
            <p
                class="text-xs text-slate-400 uppercase tracking-widest font-semibold"
            >
                Spot ID
            </p>
            <p class="text-xl font-bold">{scanResult?.spotId || "Unknown"}</p>
        </div>
    </div>

    <!-- Duration Selector -->
    <div class="glass rounded-2xl p-6 space-y-6">
        <div class="flex justify-between items-end">
            <div>
                <h3 class="font-bold text-lg">Duration</h3>
                <p class="text-slate-400 text-sm">How long will you stay?</p>
            </div>
            <div class="text-right">
                <span class="text-3xl font-bold font-display">{hours}</span>
                <span class="text-slate-400 font-semibold uppercase text-xs"
                    >hours</span
                >
            </div>
        </div>

        <input
            type="range"
            min="1"
            max="24"
            bind:value={hours}
            class="w-full h-2 bg-white/10 rounded-lg appearance-none cursor-pointer accent-primary-500"
        />

        <div
            class="flex justify-between text-xs text-slate-500 font-bold uppercase tracking-tighter"
        >
            <span>1h</span>
            <span>6h</span>
            <span>12h</span>
            <span>18h</span>
            <span>24h</span>
        </div>
    </div>

    <!-- Total & Pay -->
    <div class="mt-auto pb-6 space-y-6">
        <div class="flex justify-between items-center px-2">
            <span class="text-slate-400 font-semibold">Total Amount</span>
            <span class="text-2xl font-bold font-display text-primary-500"
                >{totalPrice.toLocaleString()} IQD</span
            >
        </div>

        <button
            on:click={pay}
            disabled={loading}
            class="bg-primary-600 hover:bg-primary-500 text-white px-6 py-4 rounded-xl font-semibold transition-all duration-300 active:scale-95 flex items-center justify-center gap-2 w-full text-lg shadow-xl shadow-primary-500/20"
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
                Processing...
            {:else}
                Pay and Start Parking
            {/if}
        </button>
    </div>
</div>
