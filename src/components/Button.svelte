<script>
	let { text, fn } = $props();
</script>

<button
	onclick={fn}
	class="m-1 rounded border px-4 py-1 transition-all duration-1000 hover:bg-black hover:text-white active:scale-125"
	>{text}</button
>
