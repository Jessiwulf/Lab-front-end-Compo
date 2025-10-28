<script setup lang="ts">
import type { Organization } from '@/types'
import { ref, computed } from 'vue'
import OrganizationService from '@/services/OrganizationService'
import { useRouter } from 'vue-router'
import { useMessageStore } from '@/stores/message'
import ImageUpload from '@/components/ImageUpload.vue'

const organization = ref<Organization>({
	id: 0,
	name: '',
	description: '',
	address: '',
	contactPerson: '',
	email: '',
	phone: '',
	website: '',
	establishedDate: '',
	images: []
})

const organizationImages = computed<string[]>({
	get: () => organization.value.images || [],
	set: (value) => {
		organization.value.images = value
	}
})

const router = useRouter()
const store = useMessageStore()

function saveOrganization() {
	console.log('Attempting to save organization:', organization.value);
	console.log('Auth token present:', !!localStorage.getItem('access_token'));

	OrganizationService.saveOrganization(organization.value)
		.then((response) => {
			console.log('Organization saved successfully:', response.data);
			router.push({ name: 'organization-list' })
			store.updateMessage('You successfully added a new organization: ' + response.data.name)
			setTimeout(() => {
				store.restMessage()
			}, 3000)
		})
		.catch((error) => {
			console.error('Error saving organization:', error);
			console.error('Error details:', error.response?.data);
			console.error('Status:', error.response?.status);

			if (error.response?.status === 403 || error.response?.status === 401) {
				store.updateMessage('Authentication error. Please log out and log in again.')
				setTimeout(() => {
					router.push({ name: 'login' })
				}, 2000)
			} else {
				router.push({ name: 'network-error-view' })
			}
		})
}
</script>

<template>
  <div class="bg-gray-50 py-12">
    <div class="max-w-3xl mx-auto bg-white p-8 rounded-xl shadow-lg">

      <h1 class="text-3xl font-bold text-gray-800 mb-8 text-center">Create an Organization</h1>

      <form @submit.prevent="saveOrganization">
        <div class="border-b pb-6 mb-6">
          <h3 class="text-xl font-semibold text-gray-700 mb-4">Basic Information</h3>
          <div class="space-y-4">
            <div>
              <label class="block text-gray-700 font-semibold mb-2">Organization Name</label>
              <input v-model="organization.name" type="text" placeholder="e.g., The Charity Foundation" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 transition" required />
            </div>
            <div>
              <label class="block text-gray-700 font-semibold mb-2">Description</label>
              <textarea v-model="organization.description" placeholder="A brief description of the organization's mission and goals." class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 transition" rows="4"></textarea>
            </div>
          </div>
        </div>

        <div class="border-b pb-6 mb-6">
          <h3 class="text-xl font-semibold text-gray-700 mb-4">Contact Information</h3>
          <div class="grid md:grid-cols-2 gap-x-6 gap-y-4">
            <div>
              <label class="block text-gray-700 font-semibold mb-2">Contact Person</label>
              <input v-model="organization.contactPerson" type="text" placeholder="Full Name" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 transition" required />
            </div>
            <div>
              <label class="block text-gray-700 font-semibold mb-2">Email</label>
              <input v-model="organization.email" type="email" placeholder="contact@organization.com" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 transition" required />
            </div>
            <div>
              <label class="block text-gray-700 font-semibold mb-2">Phone</label>
              <input v-model="organization.phone" type="tel" placeholder="Phone Number" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 transition" />
            </div>
            <div>
              <label class="block text-gray-700 font-semibold mb-2">Website (Optional)</label>
              <input v-model="organization.website" type="url" placeholder="https://www.organization.com" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 transition" />
            </div>
            <div class="md:col-span-2">
              <label class="block text-gray-700 font-semibold mb-2">Address</label>
              <input v-model="organization.address" type="text" placeholder="Full Address" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 transition" />
            </div>
          </div>
        </div>

        <div class="border-b pb-6 mb-6">
          <h3 class="text-xl font-semibold text-gray-700 mb-2">Organizer Images</h3>
          <p class="text-sm text-gray-500 mb-4">Upload up to 5 images to represent this organization.</p>
          <ImageUpload v-model="organizationImages" :max-files="5" />
          <div v-if="organization.images && organization.images.length > 0" class="image-preview mt-4">
            <img v-for="image in organization.images" :key="image" :src="image" alt="Organizer image preview" />
          </div>
        </div>

        <div>
          <h3 class="text-xl font-semibold text-gray-700 mb-4">Additional Information</h3>
          <div>
            <label class="block text-gray-700 font-semibold mb-2">Established Date</label>
            <input v-model="organization.establishedDate" type="date" class="w-full md:w-1/2 px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500 transition" />
          </div>
        </div>

        <div class="mt-8">
          <button class="w-full bg-green-500 text-white font-bold py-3 px-4 rounded-lg hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500 transition duration-300 ease-in-out flex justify-center items-center" type="submit">Create Organization</button>
        </div>
      </form>
    </div>
  </div>
</template>

<style src="@/assets/form.css"></style>

<style scoped>
.helper-text {
	margin-bottom: 0.75rem;
	color: #6b7280;
}

.image-preview {
	margin-top: 1rem;
	display: flex;
	flex-wrap: wrap;
	gap: 0.5rem;
}

.image-preview img {
	display: block;
	width: 120px;
	height: 120px;
	object-fit: cover;
	border: 1px solid #e5e7eb;
	border-radius: 0.5rem;
}
</style>
