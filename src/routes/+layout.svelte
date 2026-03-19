<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>
		The Hive - Resource Hub
	</title>
</svelte:head>

<!-- TODO: Make a separate Header Component later -->
<div class="flex min-h-screen flex-col">
	<header class="border-b border-gray-200 bg-white">
		<nav class="mx-auto max-w-6xl px-6 py-4">
			<div class="flex items-center justify-between ">
				<a href="/" class="text-2xl font-bold text-amber-600">
					The Hive
				</a>
				<div class="space-x-6">
					<a href="/" class="text-gray-600 hover:text-gray-900">Home</a>
                    <a href="/resources" class="text-gray-600 hover:text-gray-900">Resources</a>
                    <a href="/about" class="text-gray-600 hover:text-gray-900">About</a>
				</div>
			</div>
		</nav>
	</header>

	<main class="flex-1">
		{@render children()}
	</main>

	<footer class="border-t border-gray-200 bg-gray-50">
		<div class="mx-auto max-w-6xl px-6 py-8">
			<p class="text-center text-gray-600">
				Made with DETERMINATION by The Community(We Don't have a name yet)
			</p>
		</div>
	</footer>
</div>