<script lang="ts">
	import Button from './Button.svelte';
	import { Activity, Menu, X, ChevronRight } from 'lucide-svelte';
	import { Motion, AnimatePresence } from 'svelte-motion';

	let scrolled = $state(false);
	let mobileMenuOpen = $state(false);

	if (typeof window !== 'undefined') {
		window.addEventListener('scroll', () => {
			scrolled = window.scrollY > 20;
		});
	}

	const navLinks = [
		{ name: 'Solutions', href: '/#features' },
		{ name: 'Security', href: '/security' },
		{ name: 'Economic ROI', href: '/#roi' }
	];
</script>

<nav
	class="fixed top-0 left-0 right-0 z-[100] transition-all duration-500 px-6 py-6 {scrolled ? 'md:px-12 md:py-4' : 'md:px-12 md:py-8'}"
>
	<div 
		class="max-w-7xl mx-auto flex items-center justify-between transition-all duration-500 rounded-[32px] px-8 py-4 {scrolled ? 'bg-white/80 backdrop-blur-xl shadow-[0_8px_40px_rgba(0,0,0,0.04)] border border-white/50' : 'bg-transparent border border-transparent'}"
	>
		<!-- Logo Section -->
		<Motion whileHover={{ scale: 1.02 }} let:motion>
			<a href="/" use:motion class="flex items-center gap-3 group">
				<div class="bg-sage-600 p-2 rounded-xl shadow-lg shadow-sage-600/20 group-hover:rotate-6 transition-transform duration-500">
					<Activity class="text-white" size={20} />
				</div>
				<span class="text-2xl font-black text-slate-800 tracking-tighter uppercase">Birone<span class="text-sage-600">.</span></span>
			</a>
		</Motion>

		<!-- Desktop Navigation -->
		<div class="hidden md:flex items-center gap-10">
			{#each navLinks as link}
				<a 
					href={link.href} 
					class="relative group py-2 text-[10px] font-black uppercase tracking-[0.2em] text-slate-500 hover:text-slate-900 transition-colors"
				>
					{link.name}
					<span class="absolute -bottom-1 left-1/2 -translate-x-1/2 w-1 h-1 bg-sage-600 rounded-full scale-0 group-hover:scale-100 transition-transform duration-300"></span>
				</a>
			{/each}
		</div>

		<!-- Action Section -->
		<div class="hidden md:flex items-center gap-4">
			<div class="h-8 w-px bg-slate-100 mx-2"></div>
			<Button variant="primary" class="h-12 px-8 rounded-full text-[10px] font-black uppercase tracking-[0.2em] bg-slate-900 hover:bg-black shadow-xl" onclick={() => window.dispatchEvent(new CustomEvent('open-transition'))}>
				Initialize <ChevronRight size={14} class="ml-1" />
			</Button>
		</div>

		<!-- Mobile Toggle -->
		<button 
			class="md:hidden p-2 text-slate-600 hover:bg-slate-100 rounded-xl transition-colors"
			onclick={() => mobileMenuOpen = !mobileMenuOpen}
		>
			{#if mobileMenuOpen} <X size={24} /> {:else} <Menu size={24} /> {/if}
		</button>
	</div>

	<!-- Mobile Menu Overlay -->
	<AnimatePresence list={[{ key: 'mobile-menu', show: mobileMenuOpen }]}>
		{#if mobileMenuOpen}
			<Motion 
				initial={{ opacity: 0, y: -20 }} 
				animate={{ opacity: 1, y: 0 }} 
				exit={{ opacity: 0, y: -20 }} 
				let:motion
			>
				<div use:motion class="md:hidden absolute top-full left-6 right-6 mt-4 bg-white rounded-[40px] shadow-2xl border border-slate-100 p-8 flex flex-col gap-6">
					{#each navLinks as link}
						<a 
							href={link.href} 
							onclick={() => mobileMenuOpen = false}
							class="text-lg font-black text-slate-800 uppercase tracking-tight border-b border-slate-50 pb-4"
						>
							{link.name}
						</a>
					{/each}
					<Button variant="primary" class="h-16 rounded-[20px] text-sm font-black uppercase" onclick={() => { mobileMenuOpen = false; window.dispatchEvent(new CustomEvent('open-transition')); }}>
						Initialize Digital Path
					</Button>
				</div>
			</Motion>
		{/if}
	</AnimatePresence>
</nav>
