<script lang="ts">
	import Button from './Button.svelte';
	import { User, Building2, Phone, Mail, Stethoscope, ChevronRight } from 'lucide-svelte';

	let { onsuccess } = $props();

	let formData = $state({
		doctorName: '',
		specialty: '',
		clinicName: '',
		clinicSize: 'small', // small, medium, large, hospital
		email: '',
		phone: ''
	});

	function handleSubmit(e: SubmitEvent) {
		e.preventDefault();
		console.log('Demo Requested:', formData);
		onsuccess();
	}
</script>

<div class="space-y-8">
	<div>
		<h2 class="text-3xl font-bold text-slate-700 mb-2">Schedule Your Demo</h2>
		<p class="text-slate-500">Transform your practice with Birone's digital ecosystem.</p>
	</div>

	<form onsubmit={handleSubmit} class="space-y-6">
		<!-- Doctor Information -->
		<div class="space-y-4">
			<label class="flex items-center gap-2 text-sm font-bold text-slate-700 uppercase tracking-wider">
				<User size={16} class="text-sage-600" />
				Professional Information
			</label>
			<div class="grid sm:grid-cols-2 gap-4">
				<input 
					type="text" 
					placeholder="Full Name (Dr.)" 
					bind:value={formData.doctorName}
					required
					class="w-full px-5 py-3 rounded-2xl border border-slate-200 focus:border-sage-500 focus:ring-2 focus:ring-sage-500/20 outline-none transition-all"
				/>
				<input 
					type="text" 
					placeholder="Specialty" 
					bind:value={formData.specialty}
					required
					class="w-full px-5 py-3 rounded-2xl border border-slate-200 focus:border-sage-500 focus:ring-2 focus:ring-sage-500/20 outline-none transition-all"
				/>
			</div>
		</div>

		<!-- Clinic Information -->
		<div class="space-y-4">
			<label class="flex items-center gap-2 text-sm font-bold text-slate-700 uppercase tracking-wider">
				<Building2 size={16} class="text-sage-600" />
				Clinic / Cabinet Details
			</label>
			<div class="grid sm:grid-cols-2 gap-4">
				<input 
					type="text" 
					placeholder="Practice Name" 
					bind:value={formData.clinicName}
					required
					class="w-full px-5 py-3 rounded-2xl border border-slate-200 focus:border-sage-500 focus:ring-2 focus:ring-sage-500/20 outline-none transition-all"
				/>
				<select 
					bind:value={formData.clinicSize}
					class="w-full px-5 py-3 rounded-2xl border border-slate-200 focus:border-sage-500 focus:ring-2 focus:ring-sage-500/20 outline-none transition-all appearance-none bg-white"
				>
					<option value="small">Small Cabinet (1-2 MDs)</option>
					<option value="medium">Medium Clinic (3-10 MDs)</option>
					<option value="large">Large Poly-clinic (10+ MDs)</option>
					<option value="hospital">Hospital Environment</option>
				</select>
			</div>
		</div>

		<!-- Contact Information -->
		<div class="space-y-4">
			<label class="flex items-center gap-2 text-sm font-bold text-slate-700 uppercase tracking-wider">
				<Mail size={16} class="text-sage-600" />
				Contact Information
			</label>
			<div class="grid sm:grid-cols-2 gap-4">
				<input 
					type="email" 
					placeholder="Professional Email" 
					bind:value={formData.email}
					required
					class="w-full px-5 py-3 rounded-2xl border border-slate-200 focus:border-sage-500 focus:ring-2 focus:ring-sage-500/20 outline-none transition-all"
				/>
				<input 
					type="tel" 
					placeholder="Phone Number" 
					bind:value={formData.phone}
					required
					class="w-full px-5 py-3 rounded-2xl border border-slate-200 focus:border-sage-500 focus:ring-2 focus:ring-sage-500/20 outline-none transition-all"
				/>
			</div>
		</div>

		<div class="pt-4">
			<Button type="submit" class="w-full h-14 text-lg">
				Initialize Digital Assessment <ChevronRight size={20} class="ml-2" />
			</Button>
			<p class="text-center text-xs text-slate-400 mt-4">
				By clicking, you agree to our terms of service and clinical data privacy policy.
			</p>
		</div>
	</form>
</div>
