<script lang="ts">
	import { cn } from '$lib/utils';
	import { Motion } from 'svelte-motion';

	const variants = {
		primary: 'bg-sage-600 text-white hover:bg-sage-700 shadow-sm',
		secondary: 'bg-slate-700 text-white hover:bg-slate-800 shadow-sm',
		outline: 'border-2 border-sage-600 text-sage-700 hover:bg-sage-50',
		ghost: 'text-slate-700 hover:bg-slate-100',
	} as const;

	const sizes = {
		sm: 'px-4 py-2 text-sm',
		md: 'px-6 py-3 text-base',
		lg: 'px-8 py-4 text-lg font-semibold',
	} as const;

	type Variant = keyof typeof variants;
	type Size = keyof typeof sizes;

	let { 
		children, 
		variant = 'primary', 
		size = 'md', 
		class: className = '', 
		href = '',
		...rest 
	}: {
		children: any,
		variant?: Variant,
		size?: Size,
		class?: string,
		href?: string,
		[key: string]: any
	} = $props();

	const baseClasses = 'inline-flex items-center justify-center rounded-full transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-sage-500 focus:ring-offset-2 disabled:opacity-50 disabled:pointer-events-none';
</script>

<Motion 
	whileHover={{ scale: 1.02 }}
	whileTap={{ scale: 0.98 }}
	let:motion
>
	{#if href}
		<a
			{href}
			use:motion
			class={cn(baseClasses, variants[variant], sizes[size], className)}
			{...rest}
		>
			{@render children()}
		</a>
	{:else}
		<button
			use:motion
			class={cn(baseClasses, variants[variant], sizes[size], className)}
			{...rest}
		>
			{@render children()}
		</button>
	{/if}
</Motion>
