<script lang="ts">
	import { Motion, AnimatePresence } from 'svelte-motion';
	import { X, Activity } from 'lucide-svelte';
	import { cn } from '$lib/utils';

	let { show = false, onclose, children } = $props();

	function handleKeydown(e: KeyboardEvent) {
		if (e.key === 'Escape') onclose();
	}
</script>

<AnimatePresence list={[{ key: 'modal', show }]}>
	{#if show}
		<div 
			class="fixed inset-0 z-[100] flex items-center justify-center p-4 md:p-8 overflow-hidden"
			onkeydown={handleKeydown}
			role="dialog"
			aria-modal="true"
			tabindex="-1"
		>
			<!-- Backdrop -->
			<Motion
				initial={{ opacity: 0 }}
				animate={{ opacity: 1 }}
				exit={{ opacity: 0 }}
				let:motion
			>
				<div 
					use:motion
					class="absolute inset-0 bg-slate-900/40 backdrop-blur-md"
					onclick={onclose}
					onkeydown={handleKeydown}
					role="button"
					tabindex="-1"
				></div>
			</Motion>

			<!-- Floating Studio Card -->
			<Motion
				initial={{ opacity: 0, scale: 0.9, y: 40 }}
				animate={{ opacity: 1, scale: 1, y: 0 }}
				exit={{ opacity: 0, scale: 0.9, y: 40 }}
				transition={{ type: 'spring', damping: 25, stiffness: 300 }}
				let:motion
			>
				<div 
					use:motion
					class="relative w-full max-w-7xl bg-white/95 backdrop-blur-2xl rounded-[60px] shadow-[0_40px_100px_rgba(0,0,0,0.2)] border border-white flex flex-col overflow-hidden max-h-[90vh]"
				>
					<!-- Top Bar -->
					<div class="w-full px-10 py-6 flex justify-between items-center border-b border-slate-100 bg-white/50">
						<div class="flex items-center gap-3">
							<div class="bg-sage-600 p-2 rounded-xl">
								<Activity class="text-white" size={20} />
							</div>
							<span class="text-xl font-bold text-slate-700 tracking-tight uppercase">Initialization Studio</span>
						</div>
						<button 
							onclick={onclose}
							class="group p-2 rounded-full hover:bg-slate-900 transition-all duration-300"
						>
							<X size={24} class="text-slate-400 group-hover:text-white" />
						</button>
					</div>

					<!-- Content Area -->
					<div class="flex-1 overflow-y-auto p-10 md:p-16 scrollbar-hide">
						<div class="w-full max-w-6xl mx-auto">
							{@render children()}
						</div>
					</div>
				</div>
			</Motion>
		</div>
	{/if}
</AnimatePresence>

<style>
	.scrollbar-hide::-webkit-scrollbar {
		display: none;
	}
	.scrollbar-hide {
		-ms-overflow-style: none;
		scrollbar-width: none;
	}
</style>
