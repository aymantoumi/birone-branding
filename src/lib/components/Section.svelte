<script lang="ts">
	import { Motion } from 'svelte-motion';
	import { inview } from 'svelte-inview';
	import { cn } from '$lib/utils';

	let { 
		children, 
		class: className = '', 
		id = '',
		delay = 0 
	} = $props();

	let isInView = $state(false);
</script>

<div
	use:inview={{ rootMargin: '-20%' }}
	on:inview_change={(event) => {
		if (event.detail.inView) isInView = true;
	}}
>
	<Motion
		initial={{ opacity: 0, y: 20 }}
		animate={isInView ? { opacity: 1, y: 0 } : { opacity: 0, y: 20 }}
		transition={{ duration: 0.8, delay, ease: [0.16, 1, 0.3, 1] }}
		let:motion
	>
		<section
			{id}
			use:motion
			class={cn("py-20 px-6 md:px-12 lg:px-24", className)}
		>
			{@render children()}
		</section>
	</Motion>
</div>
