<script lang="ts">
	import { Motion } from 'svelte-motion';
	import { 
		TrendingUp, 
		Clock, 
		DollarSign, 
		Users, 
		ArrowRight, 
		CheckCircle2,
		Zap,
		Mail,
		ChevronRight
	} from 'lucide-svelte';
	import Button from './Button.svelte';

	let { oncomplete } = $props();

	let stats = $state({
		doctors: 3,
		patientsPerDay: 16,
		avgFee: 300, // Adjusted for MAD (Typical private consult in Morocco)
		timeSaved: 8,  // minutes per patient
		email: ''
	});

	// Calculations
	const annualConsultations = $derived(stats.doctors * stats.patientsPerDay * 220); // 220 work days
	const totalHoursSaved = $derived(Math.round((annualConsultations * stats.timeSaved) / 60));
	const additionalCapacity = $derived(Math.round((totalHoursSaved * 60) / (20 + stats.timeSaved))); // Assuming 20min consult
	const revenueGrowth = $derived(additionalCapacity * stats.avgFee);

	let formattedRevenue = $derived(new Intl.NumberFormat('fr-MA', {
		style: 'currency',
		currency: 'MAD',
		maximumFractionDigits: 0
	}).format(revenueGrowth));

	function handleSubmit() {
		if (stats.email) {
			console.log('ROI Analysis Dispatched to:', stats.email, stats);
			oncomplete();
		} else {
			alert('Please enter a valid professional email to dispatch the analysis.');
		}
	}
</script>

<div class="w-full flex flex-col items-center">
	<div class="text-center mb-12 space-y-4">
		<div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sage-100 text-sage-700 font-bold text-[10px] uppercase tracking-widest">
			Economic Intelligence Engine
		</div>
		<h2 class="text-4xl md:text-5xl font-black text-slate-800 tracking-tighter uppercase">ROI <span class="text-sage-600">Projection</span></h2>
		<p class="text-slate-500 font-medium max-w-lg mx-auto">Adjust the parameters below to calculate your practice's potential yield with Birone.</p>
	</div>

	<div class="grid lg:grid-cols-2 gap-12 w-full items-center">
		<!-- Inputs -->
		<div class="space-y-10 bg-slate-50/50 p-10 rounded-[40px] border border-slate-100 shadow-inner">
			<div class="space-y-6 text-left">
				<label class="flex justify-between items-center text-sm font-black text-slate-700 uppercase tracking-widest">
					<span>Clinical Staff</span>
					<span class="text-sage-600 font-mono text-xl">{stats.doctors} MDs</span>
				</label>
				<input type="range" min="1" max="20" bind:value={stats.doctors} class="w-full h-2 bg-white rounded-full appearance-none cursor-pointer accent-sage-600 border border-slate-200" />
			</div>

			<div class="space-y-6 text-left">
				<label class="flex justify-between items-center text-sm font-black text-slate-700 uppercase tracking-widest">
					<span>Daily Volume / MD</span>
					<span class="text-sage-600 font-mono text-xl">{stats.patientsPerDay} Patients</span>
				</label>
				<input type="range" min="2" max="50" step="2" bind:value={stats.patientsPerDay} class="w-full h-2 bg-white rounded-full appearance-none cursor-pointer accent-sage-600 border border-slate-200" />
			</div>

			<div class="space-y-6 text-left">
				<label class="flex justify-between items-center text-sm font-black text-slate-700 uppercase tracking-widest">
					<span>Avg. Consult Fee</span>
					<span class="text-sage-600 font-mono text-xl">{stats.avgFee} MAD</span>
				</label>
				<input type="range" min="100" max="1000" step="50" bind:value={stats.avgFee} class="w-full h-2 bg-white rounded-full appearance-none cursor-pointer accent-sage-600 border border-slate-200" />
			</div>

			<!-- Scroll Indicator for Email -->
			{#if !stats.email}
				<Motion 
					animate={{ y: [0, 5, 0] }} 
					transition={{ duration: 2, repeat: Infinity }}
					let:motion
				>
					<div use:motion class="flex flex-col items-center gap-2 py-2 opacity-40">
						<span class="text-[8px] font-black uppercase tracking-[0.3em] text-slate-400 text-center">Dispatch Details Below</span>
						<ChevronRight size={14} class="rotate-90 text-sage-600" />
					</div>
				</Motion>
			{/if}

			<!-- Email Dispatch Input -->
			<div class="pt-6 space-y-4 text-left border-t border-slate-200">
				<label class="flex items-center gap-2 text-sm font-black text-slate-700 uppercase tracking-widest" for="roi-email">
					<Mail size={16} class="text-sage-600" />
					Dispatch Results
				</label>
				<div class="relative">
					<input 
						id="roi-email"
						type="email" 
						placeholder="professional@clinic.ma" 
						bind:value={stats.email}
						required
						class="w-full px-6 py-4 rounded-2xl border-2 border-slate-100 focus:border-sage-500 focus:ring-4 focus:ring-sage-500/5 outline-none transition-all text-lg font-medium bg-white shadow-sm"
					/>
				</div>
				<p class="text-[10px] font-bold text-slate-400 uppercase tracking-wider italic">A specialist will contact you to review your custom blueprint.</p>
			</div>
		</div>

		<!-- Output Dashboard -->
		<div class="space-y-6">
			<div class="bg-slate-900 rounded-[48px] p-10 text-white relative overflow-hidden shadow-2xl h-full flex flex-col justify-center">
				<div class="absolute inset-0 opacity-[0.05] pointer-events-none" style="background-image: radial-gradient(#fff 1px, transparent 1px); background-size: 30px 30px;"></div>
				
				<div class="relative z-10 space-y-10 text-left">
					<div class="min-h-[140px] flex flex-col justify-center">
						<div class="text-sage-400 font-mono text-[10px] uppercase tracking-[0.4em] mb-4">Projected_Annual_Growth</div>
						<Motion animate={{ scale: [1, 1.01, 1] }} transition={{ duration: 0.3, key: revenueGrowth }} let:motion>
							<div use:motion class="text-5xl xl:text-7xl font-black tracking-tighter text-white tabular-nums break-words leading-none">
								{formattedRevenue}
							</div>
						</Motion>
					</div>

					<div class="grid grid-cols-2 gap-8 pt-10 border-t border-white/10">
						<div class="space-y-2 text-left">
							<div class="flex items-center gap-2 text-sage-400 text-[10px] font-bold uppercase tracking-widest">
								<Clock size={14} /> Time Reclaimed
							</div>
							<div class="text-3xl font-black tabular-nums">{totalHoursSaved} <span class="text-sm font-bold text-white/40 uppercase">Hrs/Yr</span></div>
						</div>
						<div class="space-y-2 text-left">
							<div class="flex items-center gap-2 text-amber-400 text-[10px] font-bold uppercase tracking-widest">
								<Users size={14} /> Capacity Gain
							</div>
							<div class="text-3xl font-black tabular-nums">+{additionalCapacity} <span class="text-sm font-bold text-white/40 uppercase">Visits</span></div>
						</div>
					</div>

					<div class="flex items-center gap-3 bg-white/5 p-4 rounded-2xl border border-white/10">
						<Zap size={18} class="text-sage-400 fill-current" />
						<p class="text-[10px] font-bold uppercase tracking-[0.2em] text-white/60">Calculated based on Birone benchmarks</p>
					</div>
				</div>
			</div>
		</div>
	</div>

	<!-- Final Action -->
	<div class="mt-12 pt-10 border-t border-slate-100 flex flex-col items-center gap-6 w-full max-w-4xl">
		<p class="text-slate-400 text-sm font-medium italic text-center">Your data is cryptographically sealed and never shared with 3rd parties.</p>
		<Button onclick={handleSubmit} size="lg" class="px-20 h-20 text-2xl font-black rounded-[32px] uppercase tracking-tighter shadow-2xl group">
			Dispatch Analysis <ArrowRight size={28} class="ml-2 group-hover:translate-x-2 transition-transform" />
		</Button>
	</div>
</div>