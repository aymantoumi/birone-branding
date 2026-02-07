<script lang="ts">
	import Navbar from '$lib/components/Navbar.svelte';
	import Section from '$lib/components/Section.svelte';
	import Button from '$lib/components/Button.svelte';
	import Card from '$lib/components/Card.svelte';
	import { 
		ShieldCheck, 
		Lock, 
		Key, 
		ShieldAlert, 
		Server, 
		Activity, 
		Eye, 
		RefreshCw,
		CheckCircle2,
		ArrowLeft,
		Zap,
		Cpu,
		Database,
		FileText,
		Fingerprint
	} from 'lucide-svelte';
	import { Motion } from 'svelte-motion';

	const securityPillars = [
		{
			id: '01',
			title: "Zero-Trust Mesh",
			description: "Absolute request verification. No user or system is trusted by default, regardless of network origin.",
			specs: ['mTLS Auth', 'IAM Isolation', 'Micro-segmentation'],
			icon: ShieldCheck
		},
		{
			id: '02',
			title: "AES-GCM Core",
			description: "Authenticated encryption providing both confidentiality and data authenticity for PHI.",
			specs: ['256-bit Keys', 'Galois Mode', 'Hardware HSM'],
			icon: Key
		},
		{
			id: '03',
			title: "Immutable Logs",
			description: "Cryptographically sealed audit trails that capture every clinical interaction with zero deletion possible.",
			specs: ['WORM Storage', 'Timestamp sync', 'Chain tracking'],
			icon: ShieldAlert
		},
		{
			id: '04',
			title: "Biometric MFA",
			description: "Hardware-level multi-factor authentication coupled with biometric clinical credentials.",
			specs: ['FIDO2 Standard', 'Clinical ID Sync', 'Instant Revoke'],
			icon: Fingerprint
		}
	];
</script>

<Navbar />

<main class="w-full bg-cream-base min-h-screen">
	<!-- 1. Header: Sovereign Security -->
	<Section class="pt-40 pb-20 relative overflow-hidden">
		<!-- Decorative Background -->
		<div class="absolute -top-40 -right-40 w-96 h-96 bg-sage-400/10 blur-[120px] rounded-full pointer-events-none"></div>
		
		<div class="max-w-7xl mx-auto px-6 relative z-10">
			<a href="/" class="inline-flex items-center gap-2 text-sage-700 font-black uppercase text-[10px] tracking-[0.3em] mb-12 hover:text-sage-600 transition-colors">
				<ArrowLeft size={16} /> Back_to_Command_Center
			</a>

			<div class="max-w-4xl space-y-8">
				<div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sage-100 text-sage-700 font-bold text-[10px] uppercase tracking-widest">
					Clinical Standard V1.0
				</div>
				<h1 class="text-6xl md:text-8xl font-black text-slate-800 tracking-tighter uppercase leading-none">
					Security <span class="text-sage-600">Sovereignty.</span>
				</h1>
				<p class="text-2xl text-slate-500 font-medium leading-relaxed max-w-2xl">
					Technical specifications of the Birone Zero-Trust ecosystem. A deep-dive into how we protect clinical data at an institutional scale.
				</p>
			</div>
		</div>
	</Section>

	<!-- 2. Cryptographic Pillars -->
	<Section class="bg-white py-32 border-y border-slate-50">
		<div class="max-w-7xl mx-auto px-6">
			<div class="grid lg:grid-cols-2 gap-12">
				{#each securityPillars as pillar, i}
					<Card delay={i * 0.1} class="p-0 border-none bg-slate-50 rounded-[60px] shadow-sm overflow-hidden group hover:bg-white hover:shadow-2xl transition-all duration-700">
						<div class="p-10 md:p-14 relative flex flex-col h-full min-h-[380px]">
							<!-- ID Label -->
							<div class="text-[10px] font-mono font-bold text-slate-300 uppercase tracking-[0.4em] mb-8 border-b border-slate-100 pb-2 flex justify-between items-center">
								<span>Protocol_0{pillar.id}</span>
								<pillar.icon size={16} class="opacity-30" />
							</div>

							<div class="relative z-10 space-y-6 flex-1">
								<h3 class="text-4xl font-black text-slate-800 uppercase tracking-tighter">{pillar.title}</h3>
								<p class="text-lg text-slate-500 font-medium leading-relaxed">{pillar.description}</p>
								
								<div class="flex flex-wrap gap-2 pt-4">
									{#each pillar.specs as spec}
										<div class="px-4 py-2 rounded-xl bg-white border border-slate-100 text-[10px] font-black text-slate-400 uppercase tracking-widest group-hover:text-sage-600 group-hover:border-sage-100 transition-all">
											{spec}
										</div>
									{/each}
								</div>
							</div>
						</div>
					</Card>
				{/each}
			</div>
		</div>
	</Section>

	<!-- 3. Infrastructure Isolation -->
	<Section class="bg-cream-base py-32 relative overflow-hidden px-6">
		<div class="max-w-7xl mx-auto grid lg:grid-cols-2 gap-24 items-center">
			<div class="space-y-10 text-left">
				<div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-200 text-slate-700 font-bold text-[10px] uppercase tracking-widest">
					Physical Safeguards
				</div>
				<h2 class="text-5xl md:text-6xl font-black text-slate-800 tracking-tighter uppercase leading-none">PHI Isolation <span class="text-sage-600">Protocol.</span></h2>
				<p class="text-xl text-slate-500 font-medium leading-relaxed">
					Patient Health Information (PHI) is isolated within a hardened vault environment. All decryption keys are managed via hardware-level HSMs, never touching the general application memory.
				</p>
				
				<div class="space-y-8">
					<div class="flex gap-6">
						<div class="w-14 h-14 rounded-2xl bg-white text-sage-600 flex items-center justify-center shadow-sm shrink-0">
							<RefreshCw size={28} />
						</div>
						<div>
							<h4 class="text-xl font-bold text-slate-700 uppercase mb-1">Rotational Entropy</h4>
							<p class="text-slate-500 font-medium">Keys are automatically rotated every 30 days using NIST-compliant random generation.</p>
						</div>
					</div>
					<div class="flex gap-6">
						<div class="w-14 h-14 rounded-2xl bg-white text-sage-600 flex items-center justify-center shadow-sm shrink-0">
							<Server size={28} />
						</div>
						<div>
							<h4 class="text-xl font-bold text-slate-700 uppercase mb-1">Geographical Residency</h4>
							<p class="text-slate-500 font-medium">Data resides strictly within selected sovereign borders to ensure legal jurisdiction compliance.</p>
						</div>
					</div>
				</div>
			</div>

			<!-- Technical Visual -->
			<div class="bg-slate-900 rounded-[60px] p-16 relative overflow-hidden shadow-2xl min-h-[500px] flex flex-col justify-center border border-white/5">
				<div class="absolute inset-0 opacity-10 pointer-events-none" style="background-image: radial-gradient(#fff 1px, transparent 1px); background-size: 40px 40px;"></div>
				
				<div class="relative z-10 space-y-12">
					<div class="flex items-center gap-6">
						<div class="w-20 h-20 rounded-3xl bg-sage-600 flex items-center justify-center text-white shadow-2xl shadow-sage-600/20"><Cpu size={40} /></div>
						<div class="space-y-1">
							<div class="text-sage-400 font-mono text-xs uppercase tracking-[0.4em]">Vault_Status</div>
							<div class="text-white text-2xl font-black uppercase">Active_Isolation</div>
						</div>
					</div>
					
					<div class="space-y-6">
						{#each [
							{ l: 'ENCRYPTION_LAYER', v: 'AES-GCM-256' },
							{ l: 'IDENTITY_PROVIDER', v: 'BIOMETRIC_MFA' },
							{ l: 'AUDIT_STATE', v: 'IMMUTABLE_LOG' }
						] as line}
							<div class="space-y-2">
								<div class="flex justify-between text-[10px] font-bold text-slate-500 uppercase tracking-widest">
									<span>{line.l}</span>
									<span class="text-sage-400">{line.v}</span>
								</div>
								<div class="h-1 w-full bg-white/5 rounded-full overflow-hidden">
									<div class="h-full bg-white/20 w-full"></div>
								</div>
							</div>
						{/each}
					</div>
				</div>
			</div>
		</div>
	</Section>

	<!-- 4. Global Compliance -->
	<Section class="bg-slate-950 text-white py-40 px-6 relative overflow-hidden">
		<!-- Background Grid & Glows -->
		<div class="absolute inset-0 opacity-[0.03] pointer-events-none" style="background-image: radial-gradient(#fff 1.5px, transparent 1.5px); background-size: 40px 40px;"></div>
		<div class="absolute top-0 left-1/2 -translate-x-1/2 w-full h-px bg-gradient-to-r from-transparent via-sage-600/50 to-transparent"></div>

		<div class="max-w-7xl mx-auto flex flex-col items-center text-center relative z-10">
			<div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-white/10 text-sage-400 font-bold text-[10px] uppercase tracking-[0.3em] mb-12 border border-white/5 backdrop-blur-md">
				<ShieldCheck size={14} class="fill-current" />
				Regulatory Fortress
			</div>
			<h2 class="text-6xl md:text-8xl font-black mb-10 text-white tracking-tighter uppercase leading-none">Global <span class="text-sage-600">Compliance.</span></h2>
			<p class="text-xl text-slate-400 max-w-3xl mb-24 font-medium leading-relaxed">
				The Birone ecosystem is architected to exceed the world's most rigorous clinical data standards through automated enforcement and continuous auditing.
			</p>

			<div class="grid md:grid-cols-3 gap-10 w-full text-left">
				{#each [
					{ 
						t: 'HIPAA ALIGNMENT', 
						id: 'US_HHS', 
						sub: ['End-to-End PHI Encryption', 'Business Associate Ready', 'Automated Access Logging'],
						ref: '45_CFR_164'
					},
					{ 
						t: 'GDPR PRIVACY', 
						id: 'EU_REGS', 
						sub: ['Sovereign Data Residency', 'Right to Erasure Tools', 'Privacy by Default Core'],
						ref: 'REG_2016_679'
					},
					{ 
						t: 'SOC 2 TYPE II', 
						id: 'OPER_VER', 
						sub: ['Continuous Audit Stream', 'Risk Mitigation Logic', 'System Availability 99.9%'],
						ref: 'AICPA_TRUST'
					}
				] as comp}
					<div class="bg-white/5 border border-white/10 p-12 rounded-[60px] hover:bg-white/10 transition-all duration-500 group relative overflow-hidden">
						<!-- Ref Badge -->
						<div class="absolute top-8 right-8 text-[8px] font-mono text-white/20 uppercase tracking-[0.4em]">
							{comp.ref}
						</div>

						<div class="space-y-10">
							<div>
								<div class="text-[10px] font-black text-sage-500 uppercase tracking-[0.3em] mb-4">Verification_{comp.id}</div>
								<h3 class="text-3xl font-black text-white uppercase tracking-tighter leading-none">{comp.t}</h3>
							</div>

							<ul class="space-y-6 flex-1">
								{#each comp.sub as item}
									<li class="flex items-center gap-4 text-slate-400 font-bold text-[10px] uppercase tracking-widest group-hover:text-white transition-colors">
										<div class="w-8 h-8 rounded-xl bg-white/5 flex items-center justify-center border border-white/5 group-hover:bg-sage-600 group-hover:text-white transition-all">
											<CheckCircle2 size={14} />
										</div>
										{item}
									</li>
								{/each}
							</ul>

							<div class="pt-8 border-t border-white/5 flex justify-between items-center">
								<span class="text-[8px] font-black text-slate-600 uppercase tracking-widest italic">Compliance_Enforced</span>
								<div class="w-2 h-2 rounded-full bg-green-500 shadow-[0_0_10px_rgba(34,197,94,0.5)] animate-pulse"></div>
							</div>
						</div>
					</div>
				{/each}
			</div>
		</div>
	</Section>

	<!-- 5. Final Technical CTA -->
	<Section class="py-40">
		<div class="max-w-5xl mx-auto text-center bg-white p-16 md:p-24 rounded-[80px] shadow-2xl border border-slate-100 relative overflow-hidden group">
			<div class="absolute -right-20 -bottom-20 w-80 h-80 bg-sage-50 rounded-full group-hover:scale-110 transition-transform duration-1000"></div>
			
			<div class="relative z-10 space-y-8">
				<h2 class="text-5xl font-black text-slate-800 uppercase tracking-tighter">Technical Assessment?</h2>
				<p class="text-xl text-slate-500 font-medium max-w-xl mx-auto leading-relaxed">
					Connect with our security infrastructure leads for a full architectural review or guided clinical security walkthrough.
				</p>
				<div class="pt-6">
					<Button variant="primary" size="lg" class="px-16 h-24 text-2xl font-black rounded-[40px] uppercase tracking-tighter shadow-2xl bg-sage-600">Request Technical Audit</Button>
				</div>
			</div>
		</div>
	</Section>

	<footer class="bg-slate-950 py-16 text-center border-t border-white/5">
		<div class="flex items-center justify-center gap-3 mb-6">
			<Activity class="text-sage-600" size={24} />
			<span class="text-white font-black uppercase tracking-widest text-xs">Birone_Security_Group</span>
		</div>
		<p class="text-slate-600 text-[10px] font-black uppercase tracking-[0.4em]">Confidential Protocol &copy; 2026</p>
	</footer>
</main>

<style>
	:global(html) { scroll-behavior: smooth; }
</style>
