<script>
	import { onMount } from 'svelte';
	import Button from '../../components/Button.svelte';

	let points = $state(0);
	let clickingPower = $state(1);
	let passiveIncome = $state(1);

	let upgradeClickCost = 100;
	let upgradePassiveCost = 500;

	onMount(() => {
		let passiveTimer = setInterval(() => {
			points += passiveIncome;
		}, 1000);
		s;

		return () => clearInterval(passiveTimer);
	});

	function increment() {
		points += clickingPower;
	}

	function upgradeClickingPower(amount) {
		if (points - amount * upgradeClickCost >= 0) {
			points -= amount * upgradeClickCost;
			clickingPower += amount;
		}
	}

	function upgradePassiveIncome(amount) {
		if (points - amount * upgradePassiveCost >= 0) {
			points -= amount * upgradePassiveCost;
			passiveIncome += amount;
		}
	}
</script>

<div
	class="flex h-screen flex-col items-center justify-center bg-gradient-to-b from-blue-300 via-blue-400 to-green-300"
>
	<div>{points}</div>
	<button
		onclick={increment}
		class="h-48 w-48 rounded-full bg-gradient-to-b from-orange-800 via-orange-900 to-orange-800 transition-all duration-100 active:scale-110"
	>
	</button>

	<div class="m-10 flex w-full border text-center">
		<div class="flex w-1/2 flex-col">
			<div>Click Upgrades</div>
			<Button text="+1 - {1 * upgradeClickCost}" fn={() => upgradeClickingPower(1)} />
			<Button text="+5 - {5 * upgradeClickCost}" fn={() => upgradeClickingPower(5)} />
			<Button text="+15 - {15 * upgradeClickCost}" fn={() => upgradeClickingPower(12)} />
			<Button text="+50 - {50 * upgradeClickCost}" fn={() => upgradeClickingPower(50)} />
		</div>
		<div class="flex w-1/2 flex-col">
			<div>Passive Upgrades</div>
			<Button text="+1 - {1 * upgradePassiveCost}" fn={() => upgradePassiveIncome(1)} />
			<Button text="+5 - {5 * upgradePassiveCost}" fn={() => upgradePassiveIncome(5)} />
			<Button text="+20 - {20 * upgradePassiveCost}" fn={() => upgradePassiveIncome(20)} />
		</div>
	</div>
</div>
