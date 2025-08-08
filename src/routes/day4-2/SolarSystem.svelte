<div class="relative h-screen bg-gradient-to-b from-black via-purple-900 to-black">
	<div
		class="aniamte-pulse absolute top-1/2 left-1/2 h-8 w-8 -translate-1/2 rounded-full bg-yellow-200"
	></div>

	<!-- stars -->
	{#each Array(100) as _, i}
		<div
			class="absolute h-0.5 w-0.5 animate-pulse rounded-full bg-white/60"
			style="top: {Math.random() * 90}vh; left: {Math.random() *
				90}vw; animation-delay: {Math.random() * 250}ms;"
		></div>
	{/each}

	<!-- mercury -->
	<div
		class="absolute top-1/2 left-1/2 h-12 w-12 -translate-1/2 animate-[spin_8s_linear_infinite] rounded-full border border-gray-200/50"
	>
		<div class="absolute h-2 w-2 translate-[3px] rounded-full bg-blue-300"></div>
	</div>

	<!-- venus -->
	<div
		class="centered h-16 w-16 animate-[spin_12s_linear_infinite] rounded-full border border-gray-200/50"
	>
		<div class="absolute h-2 w-2 translate-[5px] rounded-full bg-orange-500"></div>
	</div>

	<!-- earth -->
	<div
		class="absolute top-1/2 left-1/2 h-23 w-23 -translate-1/2 animate-[spin_16s_linear_infinite] rounded-full border border-gray-200/50"
	>
		<div
			class="absolute h-3 w-3 translate-[7px] animate-[spin_12s_linear_infinite] rounded-full bg-white bg-gradient-to-b from-blue-500 via-blue-400 to-green-300"
		>
			<div class="h-1 w-1 -translate-[3px] rounded-full bg-white"></div>
		</div>
	</div>

	<!-- mars -->
	<div
		class="centered h-30 w-30 animate-[spin_20s_linear_infinite] rounded-full border border-gray-200/50"
	>
		<div class="absolute h-2 w-2 translate-[13px] rounded-full bg-orange-700"></div>
	</div>

	<!-- jupiter -->
	<div
		class="centered h-36 w-36 animate-[spin_24s_linear_infinite] rounded-full border border-gray-200/50"
	>
		<div
			class="absolute h-2 w-2 translate-[17px] rounded-full bg-gradient-to-b from-yellow-700 via-gray-400 to-yellow-800"
		></div>
	</div>
</div>

<style>
	.centered {
		@apply absolute top-1/2 left-1/2 -translate-1/2;
	}
</style>
