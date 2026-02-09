<script lang="ts">
	import { Motion, AnimatePresence } from 'svelte-motion';
	import { 
		Zap, 
		Clock, 
		ShieldCheck, 
		TrendingUp, 
		Database, 
		Users,
		ChevronRight,
		Lock,
		Activity,
		Mail
	} from 'lucide-svelte';
	import Button from './Button.svelte';

	let { oncomplete } = $props();
	let step = $state(1);

	let config = $state({
		lostMinutes: 15,
		clinicSize: 'medium',
		specialty: '',
		email: ''
	});

	const steps = [
		{ id: 1, title: "Diagnostic", icon: Clock },
		{ id: 2, title: "Scale", icon: Users },
		{ id: 3, title: "Security", icon: ShieldCheck }
	];

	function nextStep() {
		if (step < 3) step++;
	}

	function handleFinalize() {
		if (config.email) {
			console.log('Transition Initialized:', config);
			oncomplete();
		} else {
			alert('Please enter a professional email to initialize the secure transition sequence.');
		}
	}
</script>

<div class="w-full flex flex-col items-center">
	<!-- High-Tech Stepper -->
	<div class="flex items-center justify-center gap-12 mb-20 w-full px-6">
		{#each steps as s, i}
			<div class="flex flex-col items-center gap-3 relative">
				<div class="relative">
					<div class="w-14 h-14 rounded-2xl flex items-center justify-center transition-all duration-700 z-10 relative {step >= s.id ? 'bg-sage-600 text-white shadow-xl shadow-sage-600/20' : 'bg-slate-50 text-slate-300'}">
						<s.icon size={24} />
					</div>
					{#if i < steps.length - 1}
						<div class="absolute top-1/2 left-full w-12 h-0.5 bg-slate-100 -translate-y-1/2 -z-0">
							<div class="h-full bg-sage-600 transition-all duration-700 ease-out" style="width: {step > s.id ? '100%' : '0%'}"></div>
						</div>
					{/if}
				</div>
				<span class="text-[10px] font-bold uppercase tracking-[0.3em] {step >= s.id ? 'text-sage-700' : 'text-slate-300'} text-center">{s.title}</span>
			</div>
		{/each}
	</div>

	<!-- Content Area -->
	<div class="w-full max-w-5xl min-h-[520px] flex items-center justify-center relative">
		<AnimatePresence list={[{ key: step, show: true }]}>
			{#if step === 1}
				<Motion initial={{ opacity: 0, scale: 0.98 }} animate={{ opacity: 1, scale: 1 }} exit={{ opacity: 0, scale: 0.98, position: 'absolute' }} let:motion>
					<div use:motion class="w-full flex flex-col items-center text-center space-y-16 px-6">
						<div class="space-y-4">
							<div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sage-50 text-sage-600 font-bold text-[10px] tracking-widest">Initialization Phase 01</div>
							<h2 class="text-5xl md:text-6xl font-bold text-slate-800 tracking-tighter text-center">Clinical <span class="text-sage-600 font-bold">friction.</span></h2>
							<p class="text-xl text-slate-500 max-w-xl mx-auto font-medium text-center">Quantify minutes lost per consultation to administrative overhead.</p>
						</div>
						
						<div class="w-full max-w-2xl px-10">
							<div class="relative h-24 flex flex-col justify-center">
								<input type="range" min="5" max="45" step="5" bind:value={config.lostMinutes} class="w-full h-4 bg-slate-100 rounded-full appearance-none cursor-pointer accent-sage-600 mb-8 border-4 border-white shadow-inner" />
								<div class="flex justify-between items-end">
									<div class="text-left">
										<div class="text-[10px] font-bold text-slate-400 tracking-widest mb-1 text-left">Legacy Flow</div>
										<div class="text-6xl font-bold text-slate-700 tracking-tighter tabular-nums text-left">{config.lostMinutes}<span class="text-2xl text-slate-300 ml-1">m</span></div>
									</div>
									<div class="h-16 w-px bg-slate-100"></div>
									<div class="text-right">
										<div class="text-[10px] font-bold text-sage-500 tracking-widest mb-1 text-right">Target Flow</div>
										<div class="text-6xl font-bold text-sage-600 tracking-tighter tabular-nums text-right">~2<span class="text-2xl text-slate-300 ml-1 text-right">m</span></div>
									</div>
								</div>
							</div>
						</div>

						<div class="bg-slate-900 rounded-[40px] p-8 flex items-center gap-8 max-w-xl w-full shadow-2xl relative overflow-hidden text-left">
							<div class="absolute inset-0 bg-gradient-to-r from-sage-600/10 to-transparent pointer-events-none"></div>
							<div class="w-16 h-16 rounded-2xl bg-sage-600 text-white flex items-center justify-center shadow-lg shrink-0 relative z-10 text-left">
								<TrendingUp size={32} />
							</div>
							<div class="text-left relative z-10">
								<div class="text-[10px] font-bold text-sage-400 tracking-widest mb-1 text-left text-left">Potential recovery</div>
								<p class="text-white text-lg font-bold leading-tight text-left text-left text-left">Reclaim <span class="text-sage-400 font-bold">{(config.lostMinutes * 0.8).toFixed(0)} minutes</span> of pure focus per consultation.</p>
							</div>
						</div>
					</div>
				</Motion>
			{:else if step === 2}
				<Motion initial={{ opacity: 0, scale: 0.98 }} animate={{ opacity: 1, scale: 1 }} exit={{ opacity: 0, scale: 0.98, position: 'absolute' }} let:motion>
					<div use:motion class="w-full flex flex-col items-center text-center space-y-16 px-6">
						<div class="space-y-4">
							<div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sage-50 text-sage-600 font-bold text-[10px] tracking-widest">Initialization Phase 02</div>
							<h2 class="text-5xl md:text-6xl font-bold text-slate-800 tracking-tighter text-center">Clinical <span class="text-sage-600 font-bold">scale.</span></h2>
							<p class="text-xl text-slate-500 max-w-xl mx-auto font-medium text-center">Define the operational complexity of your practice environment.</p>
						</div>
						
						<div class="grid grid-cols-2 gap-6 w-full max-w-4xl px-6">
							{#each [
								{ id: 'small', label: 'Cabinet', desc: '1-2 Practitioners', i: Users },
								{ id: 'medium', label: 'Clinic', desc: '3-10 Practitioners', i: Activity },
								{ id: 'large', label: 'Polyclinic', desc: 'Group practice', i: Database },
								{ id: 'hospital', label: 'Institutional', desc: 'Hospital / network', i: ShieldCheck }
							] as item}
								<button 
									onclick={() => config.clinicSize = item.id}
									class="group p-10 rounded-[48px] border-2 transition-all duration-500 text-left flex items-start gap-8 {config.clinicSize === item.id ? 'border-sage-600 bg-sage-50/50 shadow-xl ring-8 ring-sage-600/5' : 'border-slate-100 bg-white hover:border-sage-200'}"
								>
									<div class="w-16 h-16 rounded-2xl flex items-center justify-center transition-all duration-500 {config.clinicSize === item.id ? 'bg-sage-600 text-white shadow-lg' : 'bg-slate-50 text-slate-400 group-hover:text-sage-600'}">
										<svelte:component this={item.i} size={32} />
									</div>
									<div class="space-y-1 text-left">
										<div class="font-bold text-slate-800 text-2xl tracking-tight text-left">{item.label}</div>
										<div class="text-[10px] font-bold text-slate-400 tracking-[0.2em] text-left uppercase">{item.desc}</div>
									</div>
								</button>
							{/each}
						</div>
					</div>
				</Motion>
			{:else if step === 3}
				<Motion initial={{ opacity: 0, scale: 0.98 }} animate={{ opacity: 1, scale: 1 }} exit={{ opacity: 0, scale: 0.98, position: 'absolute' }} let:motion>
					<div use:motion class="w-full flex flex-col items-center text-center space-y-12 px-6">
						<div class="space-y-4">
							<div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sage-50 text-sage-600 font-bold text-[10px] tracking-widest">Initialization Phase 03</div>
							<h2 class="text-5xl md:text-6xl font-bold text-slate-800 tracking-tighter leading-none text-center">Secure <span class="text-sage-600 font-bold">handshake.</span></h2>
							<p class="text-xl text-slate-500 max-w-xl mx-auto font-medium text-center">Verify your clinical identity to initialize the digital bridge.</p>
						</div>
						
						<div class="w-full max-w-2xl space-y-6">
							<!-- Specialty Input -->
							<div class="relative group text-left">
								<input 
									type="text" 
									placeholder="Primary specialty" 
									bind:value={config.specialty}
									class="w-full px-12 py-8 rounded-[40px] border-2 border-slate-100 focus:border-sage-500 outline-none text-2xl font-bold transition-all text-center bg-white shadow-sm placeholder:text-slate-200"
								/>
								<div class="absolute left-10 top-1/2 -translate-y-1/2 text-slate-200 group-focus-within:text-sage-600 transition-colors pointer-events-none">
									<Activity size={32} />
								</div>
							</div>

							<!-- Email Input -->
							<div class="relative group text-left">
								<input 
									type="email" 
									placeholder="Professional email" 
									bind:value={config.email}
									required
									class="w-full px-12 py-8 rounded-[40px] border-2 border-slate-100 focus:border-sage-500 outline-none text-2xl font-bold transition-all text-center bg-white shadow-sm placeholder:text-slate-200"
								/>
								<div class="absolute left-10 top-1/2 -translate-y-1/2 text-slate-200 group-focus-within:text-sage-600 transition-colors pointer-events-none">
									<Mail size={32} />
								</div>
							</div>
						</div>

						<div class="flex flex-wrap justify-center gap-4 text-left">
							{#each ['AES-GCM 256', 'Zero-trust mesh', 'PHI isolation active'] as prot}
								<div class="flex items-center gap-3 py-4 px-8 rounded-full bg-slate-900 text-white/90 font-mono text-xs tracking-[0.3em] uppercase shadow-2xl">
									<div class="w-2 h-2 rounded-full bg-sage-400 animate-pulse text-left"></div>
									{prot}
								</div>
							{/each}
						</div>
					</div>
				</Motion>
			{/if}
		</AnimatePresence>
	</div>

	<!-- Bottom Navigation -->
	<div class="mt-16 pt-12 border-t border-slate-100 flex items-center justify-between w-full max-w-5xl mx-auto px-10">
		<div class="w-40 text-left">
			{#if step > 1}
				<button 
					onclick={() => step--} 
					class="text-slate-400 font-bold hover:text-slate-800 transition-colors tracking-[0.3em] text-[10px] text-left uppercase"
				>
					Back sequence
				</button>
			{/if}
		</div>

		<div class="flex-1 flex justify-center text-left">
			{#if step < 3}
				<Button onclick={nextStep} size="lg" class="px-20 h-24 text-3xl font-bold group rounded-[40px] tracking-tighter shadow-2xl shadow-sage-600/20">
					Continue <ChevronRight size={32} class="ml-2 group-hover:translate-x-2 transition-transform" />
				</Button>
			{:else}
				<Button onclick={handleFinalize} size="lg" variant="secondary" class="w-full h-24 text-3xl font-bold rounded-[40px] tracking-tighter shadow-2xl bg-slate-900 hover:bg-black text-white">
					Initialize transition <Zap size={32} class="ml-2 fill-current" />
				</Button>
			{/if}
		</div>
		
		<div class="w-40"></div>
	</div>
</div>
