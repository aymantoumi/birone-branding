<script lang="ts">
	import Navbar from '$lib/components/Navbar.svelte';
	import Section from '$lib/components/Section.svelte';
	import Button from '$lib/components/Button.svelte';
	import Card from '$lib/components/Card.svelte';
	import Modal from '$lib/components/Modal.svelte';
	import TransitionConfigurator from '$lib/components/TransitionConfigurator.svelte';
	import ROICalculator from '$lib/components/ROICalculator.svelte';
	import DemoForm from '$lib/components/DemoForm.svelte';
	import Toast from '$lib/components/Toast.svelte';
	import { 
		Activity, 
		ShieldCheck, 
		Stethoscope, 
		BriefcaseMedical, 
		Zap, 
		MessageSquare, 
		Lock,
		CheckCircle2,
		ArrowRight,
		TrendingUp,
		Database,
		Clock,
		Users,
		MousePointerClick,
		FileText,
		Twitter,
		Linkedin,
		Facebook,
		Instagram,
		ShieldAlert,
		ChevronRight
	} from 'lucide-svelte';
	import { Motion } from 'svelte-motion';
	import { inview } from 'svelte-inview';

	let securityInView = $state(false);
	let workflowInView = $state(false);
	
	let modalMode = $state<'transition' | 'roi' | 'demo'>('transition');
	let showDemoModal = $state(false);
	let showToast = $state(false);

	function openTransition() { 
		modalMode = 'transition';
		showDemoModal = true; 
	}
	
	function openROI() {
		modalMode = 'roi';
		showDemoModal = true;
	}

	function openDemoForm() {
		modalMode = 'demo';
		showDemoModal = true;
	}

	function closeDemo() { showDemoModal = false; }
	
	function handleActionComplete() {
		showDemoModal = false;
		setTimeout(() => { showToast = true; }, 500);
	}

	// Handle global navbar event
	if (typeof window !== 'undefined') {
		window.addEventListener('open-transition', openTransition);
	}

	const toastMessages = {
		transition: "Initialization encrypted and dispatched.",
		roi: "ROI analysis generated and sent to specialist.",
		demo: "Demo request received. Our team will reach out shortly."
	};
</script>

<Navbar />

<Modal show={showDemoModal} onclose={closeDemo}>
	{#if modalMode === 'transition'}
		<TransitionConfigurator oncomplete={handleActionComplete} />
	{:else if modalMode === 'roi'}
		<ROICalculator oncomplete={handleActionComplete} />
	{:else}
		<DemoForm onsuccess={handleActionComplete} />
	{/if}
</Modal>

<Toast 
	show={showToast} 
	message={toastMessages[modalMode]} 
	onclose={() => showToast = false} 
/>

<main class="w-full text-left">
	<!-- 1. Hero -->
	<Section class="pt-32 pb-20 bg-gradient-to-b from-sage-50/50 to-cream-base px-6">
		<div class="max-w-7xl mx-auto grid lg:grid-cols-2 gap-16 items-center px-6">
			<div class="space-y-8 text-left">
				<Motion initial={{ opacity: 0, x: -20 }} animate={{ opacity: 1, x: 0 }} transition={{ duration: 0.6 }} let:motion>
					<div use:motion class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-sage-100 text-sage-700 font-bold text-xs tracking-widest">
						<Zap size={14} /> <span>The digital standard</span>
					</div>
				</Motion>
				<Motion initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.8, delay: 0.2 }} let:motion>
					<h1 use:motion class="text-6xl md:text-8xl font-bold text-slate-800 tracking-tighter leading-none">
						Reclaim your <span class="text-sage-600 font-bold">clinical minute.</span>
					</h1>
				</Motion>
				<Motion initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.8, delay: 0.4 }} let:motion>
					<p use:motion class="text-2xl text-slate-500 max-w-xl leading-relaxed font-medium">
						Birone is an advanced decision support ecosystem designed to shield your practice from legal risk and burnout.
					</p>
				</Motion>
				<Motion initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.8, delay: 0.6 }} let:motion>
					<div use:motion class="flex flex-col sm:flex-row gap-5">
						<Button size="lg" variant="primary" onclick={openTransition} class="h-20 px-12 rounded-[24px] font-bold tracking-tighter text-xl text-nowrap shadow-2xl shadow-sage-600/20">Initialize transition</Button>
						<Button size="lg" variant="outline" onclick={openDemoForm} class="h-20 px-12 rounded-[24px] font-bold tracking-tighter text-xl border-2 text-nowrap">Schedule demo</Button>
					</div>
				</Motion>
			</div>
			
			<Motion initial={{ opacity: 0, scale: 0.95 }} animate={{ opacity: 1, scale: 1 }} transition={{ duration: 1.2 }} let:motion>
				<div use:motion class="relative bg-white p-4 rounded-[50px] shadow-2xl border border-slate-100">
					<div class="aspect-square lg:aspect-[4/3] bg-slate-900 rounded-[40px] overflow-hidden flex shadow-inner">
						<div class="w-16 border-r border-slate-800 flex flex-col items-center py-8 gap-6 bg-slate-950/50">
							<div class="w-8 h-8 rounded-lg bg-sage-600/20 flex items-center justify-center text-sage-400"><Activity size={16} /></div>
							<div class="w-8 h-8 rounded-lg bg-slate-800 flex items-center justify-center text-slate-500"><Users size={16} /></div>
							<div class="w-8 h-8 rounded-lg bg-slate-800 flex items-center justify-center text-slate-500"><Database size={16} /></div>
						</div>
						<div class="flex-1 p-8 flex flex-col gap-6 overflow-hidden text-left">
							<div class="flex justify-between items-center text-left">
								<div class="space-y-1 text-left">
									<div class="text-[8px] font-bold text-sage-500 tracking-[0.2em]">Clinical command center</div>
									<div class="text-white font-bold text-sm tracking-tight">Active consultations: 08</div>
								</div>
								<div class="px-2 py-1 rounded bg-slate-800 text-[8px] font-mono text-green-400 border border-green-400/20 tracking-widest animate-pulse">aes_gcm_active</div>
							</div>
							<div class="grid grid-cols-3 gap-4 text-left">
								<div class="bg-sage-600/10 border border-sage-600/20 rounded-2xl p-4 space-y-2 text-left">
									<Clock size={14} class="text-sage-400" />
									<div class="text-left"><div class="text-[8px] text-sage-400 font-bold tracking-wider">Avg wait</div><div class="text-white text-xl font-bold">12m</div></div>
								</div>
								<div class="bg-slate-800 border border-slate-700 rounded-2xl p-4 space-y-2 text-left">
									<TrendingUp size={14} class="text-blue-400" />
									<div class="text-left"><div class="text-[8px] text-slate-500 font-bold tracking-wider">Throughput</div><div class="text-white text-xl font-bold">+18%</div></div>
								</div>
								<div class="bg-slate-800 border border-slate-700 rounded-2xl p-4 space-y-2 text-left">
									<MessageSquare size={14} class="text-amber-400" />
									<div class="text-left"><div class="text-[8px] text-slate-500 font-bold tracking-wider">UltraMSG</div><div class="text-white text-xl font-bold">Sync</div></div>
								</div>
							</div>
							<div class="flex-1 bg-slate-800/30 border border-slate-700/50 rounded-[32px] p-6 relative">
								<div class="space-y-4">
									<div class="flex items-center gap-3">
										<div class="w-10 h-10 rounded-xl bg-sage-600/20 flex items-center justify-center text-sage-400"><Stethoscope size={20} /></div>
										<div class="text-left"><div class="text-white font-bold text-xs">Unified patient face sheet</div><div class="text-slate-500 text-[8px] font-mono">CASE_REF: #BRN-9921</div></div>
									</div>
									<div class="space-y-2 pt-2"><div class="h-1.5 w-full bg-slate-700 rounded-full overflow-hidden"><div class="h-full bg-sage-600 w-3/4"></div></div><div class="h-1.5 w-2/3 bg-slate-700 rounded-full overflow-hidden"><div class="h-full bg-sage-600 w-1/2"></div></div></div>
								</div>
							</div>
						</div>
					</div>
					<div class="absolute -top-12 -right-12 w-64 h-64 bg-sage-400/20 blur-[100px] rounded-full pointer-events-none"></div>
				</div>
			</Motion>
		</div>
	</Section>

	<!-- 2. Clinical Pillars -->
	<Section id="features" class="bg-cream-base py-32 px-6">
		<div class="max-w-7xl mx-auto px-6 text-center">
			<div class="text-center max-w-3xl mx-auto mb-24 space-y-6">
				<div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sage-100 text-sage-700 font-bold text-[10px] tracking-widest">Clinical excellence framework</div>
				<h2 class="text-5xl md:text-7xl font-bold text-slate-800 tracking-tighter leading-none">Clinical <span class="text-sage-600">pillars.</span></h2>
				<p class="text-xl text-slate-500 font-medium leading-relaxed">Strategic foundations engineered to eliminate administrative friction.</p>
			</div>
			<div class="grid lg:grid-cols-2 gap-8 lg:gap-12">
				{#each [
					{ id: '01', title: "Diagnostic precision", desc: "Unified patient face sheet aggregates historical data into a high-readability interface.", specs: ['Pattern recognition', 'Trends', 'Lab sync'], icon: Stethoscope, color: "text-sage-600", bg: "bg-sage-50" },
					{ id: '02', title: "The legal shield", desc: "Every clinical entry is cryptographically sealed with deep audit trails.", specs: ['AES-GCM 256', 'Immutability', 'Compliance'], icon: ShieldCheck, color: "text-blue-600", bg: "bg-blue-50" },
					{ id: '03', title: "Operational ROI", desc: "Intelligent command center identifies clinic bottlenecks and optimizes patient flow.", specs: ['Wait-time modeling', 'Resource allocation', 'KPIs'], icon: TrendingUp, color: "text-amber-600", bg: "bg-amber-50" },
					{ id: '04', title: "Modern engagement", desc: "Automated post-visit follow-ups and report delivery via secure UltraMSG synchronization.", specs: ['Automated loop', 'Secure reminders', 'Feedback'], icon: MessageSquare, color: "text-green-600", bg: "bg-green-50" }
				] as feature, i}
					<Card delay={i * 0.1} class="p-0 border-none bg-white rounded-[60px] shadow-2xl overflow-hidden group">
						<div class="p-10 md:p-14 relative flex flex-col h-full min-h-[400px]">
							<div class="absolute -right-4 -bottom-10 opacity-[0.04] font-bold text-[240px] text-slate-900 pointer-events-none group-hover:scale-110 transition-transform duration-1000">{feature.id}</div>
							<div class="relative z-10 space-y-8 flex-1">
								<div class="flex justify-between items-start">
									<div class="{feature.bg} {feature.color} w-20 h-20 rounded-[32px] flex items-center justify-center shadow-inner"><svelte:component this={feature.icon} size={40} /></div>
									<div class="text-[10px] font-bold text-slate-300 tracking-[0.4em] border-b border-slate-100 pb-2 text-left">PILLAR_REF_{feature.id}</div>
								</div>
								<div class="space-y-4 text-left">
									<h3 class="text-4xl font-bold text-slate-800 tracking-tighter text-left">{feature.title}</h3>
									<p class="text-xl text-slate-500 leading-relaxed font-medium max-w-md text-left">{feature.desc}</p>
								</div>
								<div class="flex flex-wrap gap-3 pt-4 text-left">
									{#each feature.specs as spec}<div class="px-4 py-2 rounded-xl bg-slate-50 border border-slate-100 text-[10px] font-bold text-slate-400 tracking-widest group-hover:text-sage-600 group-hover:bg-sage-50 transition-all">{spec}</div>{/each}
								</div>
							</div>
						</div>
					</Card>
				{/each}
			</div>
		</div>
	</Section>

	<!-- 3. Workflow -->
	<Section class="bg-white py-32 text-left overflow-hidden px-6">
		<div class="max-w-7xl mx-auto grid lg:grid-cols-2 gap-24 items-center px-6">
			<div use:inview={{ rootMargin: '-10%' }} oninview_change={(event) => { if (event.detail.inView) workflowInView = true; }}>
				<div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-100 text-slate-500 font-bold text-[10px] tracking-widest mb-6">Workflow optimization</div>
				<h2 class="text-5xl md:text-6xl font-bold text-slate-800 mb-12 tracking-tighter">Intake to insight <span class="text-sage-600 font-bold">simplified.</span></h2>
				<div class="space-y-12">
					{#each [
						{ id: '01', t: 'Asynchronous intake', d: 'Secure patient data collection before the clinical encounter.', sub: ['NLP-driven history', 'Zero-friction UX', 'Multi-channel entry'] },
						{ id: '02', t: 'Automated charting', d: 'Autonomous pattern extraction into the face sheet.', sub: ['Clinical coding (ICD)', 'Trend aggregation', 'Lab result sync'] },
						{ id: '03', t: 'Clinical loop', d: 'Automated reports and follow-ups delivered via UltraMSG.', sub: ['Encrypted dispatch', 'Patient engagement', 'Outcome tracking'] }
					] as step}
						<div class="flex gap-8 group text-left">
							<div class="flex flex-col items-center">
								<div class="w-12 h-12 rounded-2xl bg-slate-900 text-white flex items-center justify-center shrink-0 font-bold group-hover:bg-sage-600 transition-colors shadow-lg">{step.id}</div>
								<div class="flex-1 w-px bg-slate-100 my-2 group-last:hidden"></div>
							</div>
							<div class="pb-4 text-left">
								<h4 class="text-2xl font-bold text-slate-700 tracking-tight mb-2 text-left">{step.t}</h4>
								<p class="text-slate-500 font-medium mb-4 leading-relaxed text-left">{step.d}</p>
								<div class="flex flex-wrap gap-2 text-left">
									{#each step.sub as s}<span class="px-3 py-1 rounded-lg bg-slate-50 text-[10px] font-bold text-slate-400 tracking-wider border border-slate-100">{s}</span>{/each}
								</div>
							</div>
						</div>
					{/each}
				</div>
			</div>
			<div class="relative">
				<div class="bg-sage-50 rounded-[60px] p-12 h-[650px] flex flex-col items-center justify-center relative overflow-hidden shadow-inner px-6">
					<div class="w-full space-y-6 relative z-10 text-left">
						<Motion initial={{ opacity: 0, x: -30 }} animate={workflowInView ? { opacity: 1, x: 0 } : { opacity: 0, x: -30 }} transition={{ delay: 0.2 }} let:motion>
							<div use:motion class="bg-white p-6 rounded-[32px] border border-slate-100 shadow-sm max-w-sm mr-auto text-left">
								<div class="flex items-center gap-3 mb-4"><div class="w-8 h-8 rounded-full bg-slate-100 flex items-center justify-center text-slate-400"><FileText size={16} /></div><div class="text-[10px] font-bold text-slate-400 tracking-widest text-left">Unstructured_data</div></div>
								<div class="space-y-2 text-left"><div class="h-1.5 w-full bg-slate-50 rounded-full"></div><div class="h-1.5 w-3/4 bg-slate-50 rounded-full"></div></div>
							</div>
						</Motion>
						<div class="flex justify-center py-2 text-left"><div class="w-px h-12 bg-gradient-to-b from-slate-200 to-sage-400"></div></div>
						<Motion initial={{ opacity: 0, scale: 0.9 }} animate={workflowInView ? { opacity: 1, scale: 1 } : { opacity: 0, scale: 0.9 }} transition={{ delay: 0.6 }} let:motion>
							<div use:motion class="bg-white p-8 rounded-[40px] border-2 border-sage-200 shadow-2xl max-w-md mx-auto relative overflow-hidden ring-8 ring-sage-100/50 text-left">
								<div class="flex justify-between items-start mb-6 text-left">
									<div class="flex items-center gap-3 text-left">
										<div class="w-12 h-12 rounded-2xl bg-sage-600 text-white flex items-center justify-center shadow-lg"><Stethoscope size={24} /></div>
										<div class="text-left"><div class="text-slate-800 font-bold text-sm tracking-tight text-left">Clinical summary</div><div class="text-sage-600 text-[10px] font-mono font-bold text-left uppercase">Ready_for_review</div></div>
									</div>
									<div class="bg-sage-100 text-sage-700 px-3 py-1 rounded-full text-[8px] font-bold tracking-widest">High_confidence</div>
								</div>
								<div class="space-y-4 text-left text-left">
									<div class="grid grid-cols-2 gap-3 text-left"><div class="bg-slate-50 p-3 rounded-2xl border border-slate-100 text-left"><div class="text-[8px] text-slate-400 font-bold mb-1">Diagnosis</div><div class="text-xs font-bold text-slate-700">Hypertension</div></div><div class="bg-slate-50 p-3 rounded-2xl border border-slate-100 text-left"><div class="text-[8px] text-slate-400 font-bold mb-1">Risk_level</div><div class="text-xs font-bold text-amber-600">Moderate</div></div></div>
									<div class="h-1.5 w-full bg-slate-100 rounded-full overflow-hidden text-left"><div class="h-full bg-sage-600 w-2/3 transition-all duration-1000" style="width: {workflowInView ? '66%' : '0%'}"></div></div>
								</div>
							</div>
						</Motion>
						<div class="flex justify-center py-2 text-left text-left"><div class="w-px h-12 bg-gradient-to-b from-sage-400 to-blue-400"></div></div>
						<Motion initial={{ opacity: 0, y: 20 }} animate={workflowInView ? { opacity: 1, y: 0 } : { opacity: 0, y: 20 }} transition={{ delay: 1 }} let:motion>
							<div use:motion class="bg-slate-900 p-4 rounded-2xl shadow-xl max-w-[240px] mx-auto flex items-center gap-4 text-white text-left text-left">
								<div class="w-10 h-10 rounded-xl bg-blue-600/20 flex items-center justify-center text-blue-400"><MessageSquare size={20} /></div>
								<div class="text-left text-left"><div class="text-[8px] font-bold tracking-widest text-slate-500">Report_dispatched</div><div class="text-[10px] font-bold">Encrypted sync</div></div>
							</div>
						</Motion>
					</div>
					<div class="absolute top-0 left-0 w-full h-full opacity-[0.03] pointer-events-none" style="background-image: radial-gradient(#000 1.5px, transparent 1.5px); background-size: 30px 30px;"></div>
				</div>
			</div>
		</div>
	</Section>

	<!-- 4. Security -->
	<Section id="about" class="bg-forest-deep text-white py-32 relative overflow-hidden px-6">
		<div class="max-w-7xl mx-auto grid lg:grid-cols-2 gap-24 items-center">
			<div class="space-y-8 relative z-10 text-left">
				<div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-white/10 text-sage-400 font-semibold text-sm mb-4"><Lock size={16} /><span>Military-grade infrastructure</span></div>
				<h2 class="text-5xl md:text-7xl font-bold tracking-tighter leading-none text-white text-left">Your data is <span class="text-sage-400 font-bold">sovereign.</span></h2>
				<p class="text-xl text-slate-400 leading-relaxed font-medium text-left">Zero-Trust architecture ensures patient records are immutable and cryptographically sealed.</p>
				<div class="grid grid-cols-1 sm:grid-cols-2 gap-4 text-left">
					{#each [{t:'AES-GCM 256',d:'Encryption',i:ShieldCheck},{t:'Zero-Trust',d:'Isolation',i:Lock},{t:'Audit shield',d:'Immutable logs',i:FileText},{t:'Biometric MFA',d:'Access control',i:Users}] as item}
						<div class="flex flex-col gap-3 bg-white/5 p-6 rounded-3xl border border-white/5 group hover:bg-white/10 transition-colors text-left">
							<svelte:component this={item.i} class="text-sage-400" size={24} />
							<div class="text-left text-left"><div class="text-slate-200 font-bold text-sm tracking-widest text-left">{item.t}</div><div class="text-slate-500 text-[10px] font-bold text-left">{item.d}</div></div>
						</div>
					{/each}
				</div>
				<Button href="/security" variant="primary" class="h-16 px-10 rounded-full font-bold text-xs tracking-[0.2em] bg-sage-600 shadow-2xl shadow-sage-600/20">Review whitepaper</Button>
			</div>
			<div class="relative" use:inview oninview_change={(event) => { if (event.detail.inView) securityInView = true; }}>
				<Motion initial={{ opacity: 0, scale: 0.95 }} animate={securityInView ? { opacity: 1, scale: 1 } : { opacity: 0, scale: 0.95 }} transition={{ duration: 1 }} let:motion>
					<div use:motion class="bg-slate-900/80 backdrop-blur-3xl border border-white/10 p-12 rounded-[60px] shadow-2xl overflow-hidden text-left">
						<div class="bg-slate-950 p-10 space-y-8 relative text-left">
							<div class="flex justify-between items-center relative z-10 text-left">
								<div class="flex items-center gap-4 text-left text-left text-left"><div class="w-12 h-12 rounded-2xl bg-sage-600/20 flex items-center justify-center text-sage-400 shadow-inner"><Lock size={24} /></div><div class="text-left text-left text-left"><div class="text-white font-bold tracking-tight text-left">Security_core_active</div><div class="text-[10px] font-mono text-sage-500 animate-pulse text-left uppercase">Handshake_verified</div></div></div>
							</div>
							<div class="space-y-4 relative z-10 text-left text-left text-left text-left">
								<div class="h-2 w-full bg-slate-800 rounded-full overflow-hidden text-left"><div class="h-full bg-sage-400 shadow-[0_0_20px_rgba(144,171,139,0.5)] transition-all duration-[2000ms]" style="width: {securityInView ? '100%' : '0%'}"></div></div>
								<div class="flex justify-between text-[8px] font-mono text-slate-500 text-left"><span>Entropy_check</span><span>99.99% Guaranteed</span></div>
							</div>
						</div>
					</div>
				</Motion>
			</div>
		</div>
	</Section>

	<!-- 5. Initialization Path -->
	<Section class="bg-cream-base py-32 border-t border-slate-100 px-6">
		<div class="max-w-7xl mx-auto px-6 text-center">
			<div class="text-center max-w-2xl mx-auto mb-20 space-y-4 px-6">
				<div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sage-100 text-sage-700 font-bold text-[10px] tracking-widest">Deployment roadmap</div>
				<h2 class="text-5xl font-bold text-slate-800 tracking-tighter uppercase leading-none">Initialization <span class="text-sage-600 font-bold">path.</span></h2>
				<p class="text-xl text-slate-500 font-medium">A managed transition into digital clinical excellence.</p>
			</div>
			<div class="grid md:grid-cols-3 gap-8 text-left relative px-6">
				{#each [
					{ id: '01', t: 'Data ingestion', d: 'Secure migration of patient records.', i: Database, time: 'Day 1-5', sub: ['Zero-loss protocol', 'Encryption', 'ETL logic'] },
					{ id: '02', t: 'Clinical training', d: 'Workflow sessions for MDs & staff.', i: Users, time: 'Day 6-12', sub: ['Command center sync', 'Face sheet mastery', 'Onboarding'] },
					{ id: '03', t: 'Live activation', d: 'Concierge support for activation.', i: Activity, time: 'Day 14+', sub: ['Concierge launch', 'Monitoring', 'ROI setup'] }
				] as p, i}
					<div class="bg-white p-10 rounded-[40px] border border-slate-100 shadow-xl flex flex-col relative overflow-hidden group hover:border-sage-300 transition-all duration-500 z-10 {i===2?'ring-4 ring-sage-600/10':''}">
						<div class="absolute -right-6 -top-6 opacity-[0.03] group-hover:scale-110 transition-transform duration-700 text-slate-900 pointer-events-none"><svelte:component this={p.i} size={220} /></div>
						<div class="flex justify-between items-start mb-10 relative z-10 text-left">
							<div class="w-16 h-16 rounded-2xl flex items-center justify-center {i===2?'bg-sage-600 text-white shadow-lg shadow-sage-600/30':'bg-sage-50 text-sage-600'}"><svelte:component this={p.i} size={32} /></div>
							<div class="text-right text-left text-left"><div class="text-[10px] font-bold text-slate-400 mb-1 text-left">Phase_{p.id}</div><div class="text-xs font-mono font-bold text-sage-600 text-left">{p.time}</div></div>
						</div>
						<h4 class="text-2xl font-bold mb-4 uppercase tracking-tight relative z-10 text-slate-800 text-left">{p.t}</h4>
						<p class="text-sm text-slate-500 font-medium mb-8 relative z-10 leading-relaxed text-left">{p.d}</p>
						<div class="space-y-3 mb-10 relative z-10 text-left text-left">
							{#each p.sub as item}<div class="flex items-center gap-3 text-[10px] font-bold text-slate-400 tracking-wider group-hover:text-slate-600 transition-colors text-left"><div class="w-1.5 h-1.5 rounded-full bg-sage-400"></div>{item}</div>{/each}
						</div>
						{#if i===2} <button onclick={openTransition} class="w-full py-5 bg-sage-600 text-white rounded-2xl font-bold uppercase text-xs shadow-xl flex items-center justify-center gap-2 hover:bg-sage-700 transition-all relative z-10">Start sequence <Zap size={16} class="fill-current" /></button>
						{:else} <div class="pt-6 border-t border-slate-50 flex justify-between items-center relative z-10"><span class="text-[10px] font-bold tracking-widest text-slate-400 italic text-left uppercase">Ready_for_sync</span><ArrowRight size={14} class="text-slate-200" /></div> {/if}
					</div>
				{/each}
			</div>
		</div>
	</Section>

	<!-- 6. ROI -->
	<Section id="roi" class="bg-white py-32 px-6 overflow-hidden">
		<div class="max-w-7xl mx-auto grid lg:grid-cols-2 gap-24 items-center px-6">
			<div class="order-2 lg:order-1 grid grid-cols-2 gap-6 text-left relative px-6 text-left">
				{#each [
					{ t: 'Live analytics', d: 'Throughput', i: Activity, sub: ['Wait-time tracking', 'Consult density', 'Flow KPIs'] },
					{ t: 'Optimization', d: 'Resources', i: Users, sub: ['Peak prediction', 'Zone-staffing', 'Overhead fix'] },
					{ t: 'Auto charting', d: 'Automation', i: Database, sub: ['40% less entry', 'ICD auto-coding', 'EHR sync'] },
					{ t: '90-Day ROI', d: 'Growth', i: TrendingUp, active: true, sub: ['Quarterly report', 'Capacity gain', 'Revenue leakage'] }
				] as item}
					<div class="p-8 rounded-[40px] border border-slate-100 shadow-xl flex flex-col relative overflow-hidden group hover:border-sage-300 transition-all duration-500 {item.active ? 'bg-sage-600 text-white shadow-sage-600/20' : 'bg-slate-50/50 backdrop-blur-sm'} text-left text-left">
						<div class="mb-6 text-left text-left text-left"><div class="w-14 h-14 rounded-2xl flex items-center justify-center {item.active ? 'bg-white/20 text-white' : 'bg-white text-sage-600 shadow-sm'} text-left text-left text-left"><svelte:component this={item.i} size={28} /></div></div>
						<h4 class="text-xl font-bold mb-2 uppercase tracking-tight {item.active ? 'text-white' : 'text-slate-800'} text-left text-left">{item.t}</h4>
						<div class="text-[10px] font-bold tracking-[0.2em] mb-6 {item.active ? 'text-sage-200' : 'text-sage-600'} text-left text-left">{item.d}</div>
						<div class="space-y-2 mt-auto text-left text-left">
							{#each item.sub as s}<div class="flex items-center gap-2 text-[9px] font-bold tracking-wider {item.active ? 'text-white/60' : 'text-slate-400'} text-left text-left"><div class="w-1 h-1 rounded-full {item.active ? 'bg-white/40' : 'bg-sage-400'}"></div>{s}</div>{/each}
						</div>
					</div>
				{/each}
			</div>
			<div class="order-1 lg:order-2 space-y-8 text-left px-6 text-left">
				<div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-sage-100 text-sage-700 font-bold text-xs tracking-widest text-left uppercase"><TrendingUp size={14} /><span>Economic intelligence</span></div>
				<h2 class="text-5xl md:text-7xl font-bold text-slate-800 leading-tight tracking-tighter text-left text-left">Efficiency <span class="text-sage-600 font-bold text-left text-left">scales.</span></h2>
				<p class="text-xl text-slate-500 leading-relaxed font-medium max-w-xl text-left text-left">Return on investment in medical software is about capacity. Birone eliminates revenue leakage and optimizes growth.</p>
				<div class="space-y-4 pt-4 text-left text-left text-left">
					<Button variant="secondary" size="lg" class="group h-20 px-12 rounded-[24px] font-bold uppercase text-sm tracking-widest shadow-2xl" onclick={openROI}>Request ROI analysis <ArrowRight size={24} class="ml-3 group-hover:translate-x-2 transition-transform" /></Button>
					<p class="text-slate-400 text-[10px] font-bold tracking-widest px-4 italic text-left text-left uppercase">* Average yields across 200+ deployments</p>
				</div>
			</div>
		</div>
	</Section>

	<!-- 7. CTA -->
	<Section class="bg-sage-600 py-40 text-white text-center px-6 relative overflow-hidden text-center text-center">
		<div class="absolute inset-0 opacity-10 pointer-events-none text-center text-center text-center" style="background-image: radial-gradient(#fff 2px, transparent 2px); background-size: 40px 40px;"></div>
		<div class="max-w-5xl mx-auto space-y-12 relative z-10 text-center text-center text-center">
			<div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-white/10 text-white font-bold text-[10px] tracking-[0.3em] backdrop-blur-md border border-white/10 mx-auto text-center text-center uppercase">
				<Zap size={14} class="fill-current text-center text-center" /><span>Final sequence</span>
			</div>
			<div class="space-y-6 text-center text-center text-center text-center text-center">
				<h2 class="text-7xl md:text-9xl font-bold tracking-tighter text-white uppercase leading-[0.85] text-center text-center text-center">Ready to <span class="text-sage-900/30 font-bold text-center text-center text-center">bridge?</span></h2>
				<p class="text-2xl text-sage-100 leading-relaxed font-medium max-w-2xl mx-auto text-center text-center text-center">Transition from legacy friction to precision. Standing by.</p>
			</div>
			<div class="flex flex-col sm:flex-row gap-6 justify-center pt-8 text-center text-center">
				<Button size="lg" onclick={openTransition} class="bg-white text-sage-700 hover:bg-sage-50 px-16 h-24 text-2xl font-bold uppercase tracking-tighter rounded-[40px] shadow-2xl group transition-all text-nowrap text-center text-center">Initialize transition <ChevronRight size={32} class="ml-2 group-hover:translate-x-2 transition-transform text-center text-center" /></Button>
				<Button size="lg" onclick={openDemoForm} variant="outline" class="border-2 border-white/30 text-white hover:bg-white/10 px-16 h-24 text-2xl font-bold uppercase tracking-tighter rounded-[40px] text-nowrap backdrop-blur-sm text-center text-center">Speak with expert</Button>
			</div>
		</div>
	</Section>

	<footer class="bg-slate-950 text-slate-400 py-32 px-12 border-t border-white/5 text-left text-left text-left">
		<div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-16 lg:gap-24 text-left text-left text-left">
			<div class="col-span-1 md:col-span-2 lg:col-span-1 space-y-8 text-left text-left text-left text-left text-left">
				<div class="flex items-center gap-3 text-left text-left text-left text-left text-left"><div class="bg-sage-600 p-2 rounded-xl shadow-lg shadow-sage-600/20 text-left text-left text-left"><Activity class="text-white" size={28} /></div><span class="text-3xl font-bold text-white tracking-tighter uppercase text-left text-left text-left">Birone<span class="text-sage-600 text-left text-left text-left">.</span></span></div>
				<p class="text-lg font-medium leading-relaxed max-w-sm text-slate-500 text-left text-left text-left text-left text-left text-left text-left">Reclaiming the clinical minute through intelligent support.</p>
				<div class="flex gap-4 text-left text-left text-left text-left text-left text-left text-left text-left text-left">
					{#each [{ i: Twitter, h: 'hover:bg-blue-400' }, { i: Linkedin, h: 'hover:bg-blue-600' }, { i: Facebook, h: 'hover:bg-blue-700' }, { i: Instagram, h: 'hover:bg-pink-600' }] as social}
						<a href="#" class="w-12 h-12 rounded-2xl bg-white/5 border border-white/5 flex items-center justify-center text-slate-500 hover:text-white transition-all hover:-translate-y-1 {social.h} text-left text-left text-left text-left text-left text-left text-left"><svelte:component this={social.i} size={20} /></a>
					{/each}
				</div>
			</div>
			<div class="space-y-8 text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left"><h4 class="text-white text-xs font-bold uppercase tracking-[0.3em] text-left text-left text-left text-left text-left text-left">Platform</h4><ul class="space-y-5 text-left text-left text-left text-left text-left">{#each ['Command center', 'Face sheet', 'UltraMSG sync', 'Security hub'] as link}<li><a href="/#features" class="text-sm font-bold uppercase tracking-widest hover:text-sage-400 transition-colors text-left text-left text-left text-left text-left text-left">{link}</a></li>{/each}</ul></div>
			<div class="space-y-8 text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left"><h4 class="text-white text-xs font-bold uppercase tracking-[0.3em] text-left text-left text-left text-left text-left text-left text-left">Company</h4><ul class="space-y-5 text-left text-left text-left text-left text-left text-left text-left">{#each ['Clinical ethics', 'Research & ROI', 'Support', 'Status'] as link}<li><a href="/security" class="text-sm font-bold uppercase tracking-widest hover:text-sage-400 transition-colors text-left text-left text-left text-left text-left text-left text-left text-left">{link}</a></li>{/each}</ul></div>
			<div class="space-y-8 text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left"><h4 class="text-white text-xs font-bold uppercase tracking-[0.3em] text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left">Infrastructure</h4><div class="bg-white/5 p-6 rounded-3xl border border-white/5 space-y-4 text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left"><div class="flex items-center gap-2 text-xs font-bold text-sage-400 tracking-widest text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left uppercase"><div class="w-1.5 h-1.5 rounded-full bg-sage-500 animate-pulse text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left"></div>Node_east_active</div><p class="text-[10px] font-bold text-slate-500 uppercase leading-relaxed tracking-wider text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left">99.99% uptime.</p><Button variant="outline" size="sm" onclick={openDemoForm} class="w-full h-12 text-[10px] border-white/10 text-white font-bold uppercase text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left">Technical audit</Button></div></div>
		</div>
		<div class="max-w-7xl mx-auto border-t border-white/5 mt-24 pt-12 flex flex-col md:flex-row justify-between items-center gap-8 px-6 text-left text-left text-left text-left text-left text-left text-left text-left text-left">
			<div class="flex flex-col md:flex-row items-center gap-4 md:gap-8 text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left"><p class="text-[10px] font-bold uppercase tracking-[0.4em] opacity-30 text-white text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left">&copy; 2026 Birone Medical Systems</p><div class="h-4 w-px bg-white/10 hidden md:block text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left"></div><div class="flex gap-8 text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left uppercase"><a href="/security" class="text-[10px] font-bold uppercase tracking-[0.4em] text-slate-500 hover:text-white transition-colors text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left">Privacy_protocol</a><a href="/security" class="text-[10px] font-bold uppercase tracking-[0.4em] text-slate-500 hover:text-white transition-colors text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left">Terms_of_service</a></div></div>
			<div class="flex items-center gap-2 text-[10px] font-bold text-slate-600 uppercase tracking-[0.4em] text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left text-left"><ShieldCheck size={14} />Verified_clinical_environment</div>
		</div>
	</footer>
</main>

<style>
	:global(html) { scroll-behavior: smooth; }
</style>