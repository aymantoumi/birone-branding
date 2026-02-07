<script lang="ts">
	import { Motion, AnimatePresence } from 'svelte-motion';
	import { CheckCircle2, X } from 'lucide-svelte';

	let { show = false, message = '', onclose } = $props();

	$effect(() => {
		if (show) {
			const timer = setTimeout(onclose, 5000);
			return () => clearTimeout(timer);
		}
	});
</script>

<AnimatePresence list={[{ key: 'toast', show }]}>
	{#if show}
		<div class="fixed bottom-10 left-1/2 -translate-x-1/2 z-[200] w-full max-w-md px-6">
			<Motion
				initial={{ opacity: 0, y: 50, scale: 0.9 }}
				animate={{ opacity: 1, y: 0, scale: 1 }}
				exit={{ opacity: 0, scale: 0.9, transition: { duration: 0.2 } }}
				let:motion
			>
				<div use:motion class="bg-slate-900 text-white p-5 rounded-[24px] shadow-[0_20px_50px_rgba(0,0,0,0.3)] border border-white/10 flex items-center gap-4 relative overflow-hidden">
					<div class="absolute inset-0 bg-gradient-to-r from-sage-600/20 to-transparent pointer-events-none"></div>
					<div class="w-10 h-10 rounded-xl bg-sage-600 flex items-center justify-center shrink-0 shadow-lg relative z-10">
						<CheckCircle2 size={24} class="text-white" />
					</div>
					<div class="flex-1 relative z-10">
						<p class="font-bold text-sm uppercase tracking-wider">Request Dispatched</p>
						<p class="text-slate-400 text-xs font-medium">{message}</p>
					</div>
					<button onclick={onclose} class="p-2 hover:bg-white/10 rounded-lg transition-colors text-slate-500 hover:text-white shrink-0 relative z-10">
						<X size={18} />
					</button>
				</div>
			</Motion>
		</div>
	{/if}
</AnimatePresence>
