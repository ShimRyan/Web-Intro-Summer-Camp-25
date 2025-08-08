<script>
	import Button from '../../components/Button.svelte';
</script>

<div class="w-full bg-blue-300">
	<div class="prose p-5">
		<h1 class="text-center">Ryan's Profile</h1>

		<hr />

		<div
			class="profile-image h-20 w-20 overflow-hidden rounded-full bg-black bg-cover bg-center"
		></div>
		<div>Ryan Shim</div>
		<div>high school student</div>

		<h2>About Me</h2>

		<p>Hi my name is Ryan.</p>

		<h2>Haiku Exercise</h2>
		<div class="bg-orange-300 text-center">The Setting Sun Allows</div>
		<div class="bg-green-300 text-center">Sand beneath my feet feels cold</div>
		<div class="bg-purple-300 text-center">Crashing Waves Sing Out</div>

		<h2>Components</h2>

		<div><Button1 text={'Click Me'} message={'I was clicked'} /></div>
		<div><Button2 text={'Start'} message={'Do you want to start?'} /></div>
		<div><Button3 text={'Stop'} message={'Are you sure you want to stop?'} /></div>
	</div>
</div>

<style>
	.profile-image {
		background-image: url('https://images.unsplash.com/photo-1520942702018-0862200e6873?q=80&w=1470&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D');
	}
</style>
