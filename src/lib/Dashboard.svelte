<script>
    import { createEventDispatcher } from "svelte";
    const dispatch = createEventDispatcher();

    let loading = false;

    function handleScan() {
        if (typeof my === "undefined") {
            alert("Please run this inside SuperQi MiniApp");
            // For testing purposes
            // dispatch('scan', { spotId: 'P-101', location: 'Al-Mansour' });
            return;
        }

        my.scan({
            type: "qr",
            success: (res) => {
                // Assuming the QR contains some spot data
                dispatch("scan", { spotId: res.code });
            },
            fail: (err) => {
                console.error(err);
            },
        });
    }

    function logout() {
        dispatch("logout");
    }
</script>

<div class="flex-1 flex flex-col gap-6 fade-in">
    <!-- Header -->
    <div class="flex justify-between items-center py-4">
        <div class="flex items-center gap-3">
            <div
                class="w-10 h-10 rounded-full bg-primary-500/20 flex items-center justify-center border border-primary-500/30"
            >
                <span class="text-primary-500 font-bold">Qi</span>
            </div>
            <div>
                <p
                    class="text-xs text-slate-400 font-semibold uppercase tracking-wider"
                >
                    Welcome back
                </p>
                <p class="font-display font-semibold">User</p>
            </div>
        </div>
        <button
            on:click={logout}
            class="p-2 text-slate-400 hover:text-white transition-colors"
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
                    stroke-width="1.5"
                    d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"
                />
            </svg>
        </button>
    </div>

    <!-- Hero Card -->
    <div class="glass rounded-2xl p-6 relative overflow-hidden group">
        <div
            class="absolute -right-4 -top-4 w-32 h-32 bg-primary-500/10 rounded-full blur-3xl group-hover:bg-primary-500/20 transition-all duration-500"
        ></div>
        <div class="relative z-10 space-y-4">
            <h2 class="text-2xl font-bold font-display">Ready to park?</h2>
            <p class="text-slate-400">
                Scan the QR code on the parking spot to start your session.
            </p>
            <button
                on:click={handleScan}
                class="bg-primary-600 hover:bg-primary-500 text-white px-6 py-4 rounded-xl font-semibold transition-all duration-300 active:scale-95 flex items-center justify-center gap-2 w-full text-lg shadow-lg shadow-primary-500/20"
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
                        stroke-width="1.5"
                        d="M12 4v1m6 11h2m-6 0h-2v4m0-11v3m0 0h.01M12 12h4.01M16 20h4M4 12h4m12 0h.01M5 8h2a1 1 0 001-1V5a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1zm12 0h2a1 1 0 001-1V5a1 1 0 00-1-1h-2a1 1 0 00-1 1v2a1 1 0 001 1zM5 17h2a1 1 0 001-1v-2a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1z"
                    />
                </svg>
                Scan QR Code
            </button>
        </div>
    </div>

    <!-- Recent Activity (Static Mock) -->
    <div class="space-y-4">
        <h3
            class="text-sm font-semibold text-slate-400 uppercase tracking-widest px-1"
        >
            Nearby Spots
        </h3>
        <div class="grid grid-cols-1 gap-3">
            {#each ["Al-Mansour P1", "Karada Center"] as location}
                <div
                    class="glass rounded-2xl p-4 flex items-center justify-between border-white/5"
                >
                    <div class="flex items-center gap-3">
                        <div
                            class="w-10 h-10 rounded-xl bg-white/5 flex items-center justify-center"
                        >
                            <svg
                                class="w-5 h-5 text-slate-400"
                                fill="none"
                                stroke="currentColor"
                                viewBox="0 0 24 24"
                            >
                                <path
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"
                                />
                                <path
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"
                                />
                            </svg>
                        </div>
                        <div>
                            <p class="font-semibold text-sm">{location}</p>
                            <p class="text-xs text-slate-500">Available now</p>
                        </div>
                    </div>
                    <span
                        class="text-xs font-bold text-green-500 bg-green-500/10 px-2 py-1 rounded"
                        >Active</span
                    >
                </div>
            {/each}
        </div>
    </div>
</div>
