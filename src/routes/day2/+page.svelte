<script>
	import Button from '../../components/Button.svelte';
	import LoadingBar from '../../components/LoadingBar.svelte';
	import HorseRace from './HorseRace.svelte';
	let progress = $state(10);

	function increment() {
		progress += 10;
		if (progress > 100) {
			progress = 100;
		}
	}

	function decrement() {
		progress -= 10;
		if (0 > progress) {
			progress = 0;
		}
	}

	function reset() {
		progress = 0;
	}
</script>

<HorseRace></HorseRace>

<Button text={'Increment'} fn={increment}></Button>
<Button text={'Decrement'} fn={decrement}></Button>
<Button text={'Reset'} fn={reset}></Button>

<div class="bg-red-500 transition-all duration-1000 hover:bg-blue-500">Transition</div>

<div class="m-2 h-10 w-15 border transition-all duration-1000 hover:bg-green-400">Box 1</div>
<div class="m-2 h-10 w-15 border transition-all duration-1000 hover:w-20 hover:text-right">
	Box 2
</div>
<div
	class="m-2 h-10 w-15 border transition-all duration-1000 hover:rounded-full hover:text-blue-500"
>
	Box 3
</div>
<div
	class="m-2 h-10 w-15 border transition-all duration-1000 hover:h-25 hover:bg-yellow-300 hover:text-pink-500"
>
	Box 4
</div>

<LoadingBar color={'bg-blue-500'} current={progress} max={100}></LoadingBar>
