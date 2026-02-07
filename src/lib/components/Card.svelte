<script lang="ts">
	import { cn } from '$lib/utils';
	import { Motion } from 'svelte-motion';
	import { inview } from 'svelte-inview';

	let { 
		children, 
		class: className = '',
		delay = 0
	} = $props();

	let isInView = $state(false);
</script>

<div
	use:inview={{ rootMargin: '-10%' }}
	on:inview_change={(event) => {
		if (event.detail.inView) isInView = true;
	}}
	class="h-full"
>
	<Motion
		initial={{ opacity: 0, y: 20 }}
		animate={isInView ? { opacity: 1, y: 0 } : { opacity: 0, y: 20 }}
		transition={{ duration: 0.5, delay }}
		whileHover={{ y: -5 }}
		let:motion
	>
		<div
			use:motion
			class={cn(
				"bg-white p-8 rounded-brand shadow-[0_8px_30px_rgb(0,0,0,0.04)] border border-slate-100 flex flex-col gap-4 h-full",
				className
			)}
		>
			{@render children()}
		</div>
	</Motion>
</div>
