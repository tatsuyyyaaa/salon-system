<template>
  <div>
    <!-- Header -->
    <div class="d-flex justify-space-between align-center mb-6">
      <div>
        <h1 class="text-h4 font-weight-bold text-salon-dark"> Salon Services</h1>
        <p class="text-subtitle-1 text-salon-medium">Manage salon services, products, and inventory</p>
      </div>
      <v-btn 
        color="salon-medium" 
        @click="createServiceDialog = true" 
        prepend-icon="mdi-plus"
        rounded="lg"
        size="large"
      >
        Add Service
      </v-btn>
    </div>

    <!-- Services Table -->
    <v-card class="pa-4 rounded-lg" elevation="2">
      <v-card-title class="pa-0 pb-4">
        <div class="d-flex align-center">
          <v-icon color="salon-dark" class="mr-2">mdi-menu</v-icon>
          <span class="text-h6">Services & Products</span>
          <v-chip color="salon-light" text-color="salon-dark" class="ml-3" size="small">
            {{ services.length }} items
          </v-chip>
        </div>
      </v-card-title>
      
      <v-data-table 
        :items="services" 
        :headers="headers" 
        :loading="loading"
        class="elevation-1 rounded-lg"
      >
        <template v-slot:loading>
          <div class="text-center py-8">
            <v-progress-circular indeterminate color="salon-dark" size="48"></v-progress-circular>
            <div class="mt-4 text-subtitle-1">Loading services...</div>
          </div>
        </template>
        
        <template v-slot:[`item.price`]="{ item }">
          <div class="font-weight-bold text-salon-dark">
            ${{ item.price }}
          </div>
        </template>
        
        <template v-slot:[`item.stock`]="{ item }">
          <div class="text-center font-weight-medium">
            {{ item.stock }}
          </div>
        </template>
        
        <template v-slot:[`item.createdAt`]="{ item }">
          <div class="text-caption text-medium-emphasis">
            {{ formatDate(item.createdAt) }}
          </div>
        </template>
        
        <template v-slot:[`item.actions`]="{ item }">
          <div class="d-flex gap-2">
            <v-btn 
              color="salon-medium" 
              size="small" 
              variant="text"
              @click="viewService(item)"
              prepend-icon="mdi-eye-outline"
              class="action-btn"
            >
              View
            </v-btn>
            <v-btn 
              color="salon-medium" 
              size="small" 
              variant="text"
              @click="editService(item)"
              prepend-icon="mdi-pencil-outline"
              class="action-btn"
            >
              Edit
            </v-btn>
            <v-btn 
              color="salon-medium" 
              size="small" 
              variant="text"
              @click="deleteService(item)"
              prepend-icon="mdi-delete-outline"
              class="action-btn"
            >
              Delete
            </v-btn>
          </div>
        </template>
      </v-data-table>
    </v-card>

    <!-- CREATE DIALOG -->
    <v-dialog width="500" v-model="createServiceDialog" persistent>
      <v-card class="rounded-lg">
        <v-toolbar color="salon-medium" class="rounded-t-lg">
          <v-toolbar-title class="text-white">
            <v-icon start color="white">mdi-plus</v-icon>
            Add Service / Product
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn icon @click="createServiceDialog = false" color="white" variant="text">
            <v-icon>mdi-close</v-icon>
          </v-btn>
        </v-toolbar>
        <v-card-text class="pa-6">
          <v-form class="pt-3 pb-2" ref="createForm">
            <v-text-field 
              v-model="serviceName" 
              label="Service / Product Name" 
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-scissors-cutting"
              class="mb-4"
            ></v-text-field>
            
            <v-select
              v-model="serviceType"
              :items="types"
              label="Type"
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-tag"
              class="mb-4"
            ></v-select>
            
            <v-row>
              <v-col cols="6">
                <v-text-field 
                  v-model.number="servicePrice" 
                  label="Price ($)" 
                  type="number" 
                  required
                  variant="outlined"
                  density="comfortable"
                  prepend-inner-icon="mdi-currency-usd"
                  class="mb-4"
                ></v-text-field>
              </v-col>
              <v-col cols="6">
                <v-text-field 
                  v-model.number="serviceStock" 
                  label="Stock" 
                  type="number" 
                  required
                  variant="outlined"
                  density="comfortable"
                  prepend-inner-icon="mdi-package-variant-closed"
                  class="mb-6"
                ></v-text-field>
              </v-col>
            </v-row>
            
            <div class="d-flex gap-2">
              <v-btn 
                @click="createServiceDialog = false" 
                variant="outlined" 
                color="grey" 
                class="flex-grow-1"
                rounded="lg"
              >
                Cancel
              </v-btn>
              <v-btn 
                @click="createService()" 
                color="salon-medium" 
                class="flex-grow-1"
                :loading="creating"
                rounded="lg"
                prepend-icon="mdi-check"
              >
                Add
              </v-btn>
            </div>
          </v-form>
        </v-card-text>
      </v-card>
    </v-dialog>

    <!-- EDIT DIALOG -->
    <v-dialog width="500" v-model="editServiceDialog" persistent>
      <v-card class="rounded-lg">
        <v-toolbar color="salon-medium" class="rounded-t-lg">
          <v-toolbar-title class="text-white">
            <v-icon start color="white">mdi-pencil</v-icon>
            Edit Service / Product
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn icon @click="editServiceDialog = false" color="white" variant="text">
            <v-icon>mdi-close</v-icon>
          </v-btn>
        </v-toolbar>
        <v-card-text class="pa-6">
          <v-form class="pt-3 pb-2" ref="editForm">
            <v-text-field 
              v-model="editServiceData.name" 
              label="Service / Product Name" 
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-scissors-cutting"
              class="mb-4"
            ></v-text-field>
            
            <v-select
              v-model="editServiceData.type"
              :items="types"
              label="Type"
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-tag"
              class="mb-4"
            ></v-select>
            
            <v-row>
              <v-col cols="6">
                <v-text-field 
                  v-model.number="editServiceData.price" 
                  label="Price ($)" 
                  type="number" 
                  required
                  variant="outlined"
                  density="comfortable"
                  prepend-inner-icon="mdi-currency-usd"
                  class="mb-4"
                ></v-text-field>
              </v-col>
              <v-col cols="6">
                <v-text-field 
                  v-model.number="editServiceData.stock" 
                  label="Stock" 
                  type="number" 
                  required
                  variant="outlined"
                  density="comfortable"
                  prepend-inner-icon="mdi-package-variant-closed"
                  class="mb-6"
                ></v-text-field>
              </v-col>
            </v-row>
            
            <div class="d-flex gap-2">
              <v-btn 
                @click="editServiceDialog = false" 
                variant="outlined" 
                color="grey" 
                class="flex-grow-1"
                rounded="lg"
              >
                Cancel
              </v-btn>
              <v-btn 
                @click="updateService()" 
                color="salon-medium" 
                class="flex-grow-1"
                :loading="updating"
                rounded="lg"
                prepend-icon="mdi-check"
              >
                Update
              </v-btn>
            </div>
          </v-form>
        </v-card-text>
      </v-card>
    </v-dialog>

    <!-- VIEW DIALOG -->
    <v-dialog width="500" v-model="viewServiceDialog">
      <v-card class="rounded-lg">
        <v-toolbar color="salon-medium" class="rounded-t-lg">
          <v-toolbar-title class="text-white">
            <v-icon start color="white">mdi-information</v-icon>
            Service / Product Details
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn icon @click="viewServiceDialog = false" color="white" variant="text">
            <v-icon>mdi-close</v-icon>
          </v-btn>
        </v-toolbar>
        <v-card-text class="pa-6">
          <div class="d-flex align-center mb-6">
            <div class="salon-avatar">
              <v-icon size="48" color="salon-dark">mdi-scissors-cutting</v-icon>
            </div>
            <div class="ml-4">
              <div class="text-h5 font-weight-bold">{{ viewServiceData.name }}</div>
              <v-chip color="salon-light" text-color="salon-dark" size="small">
                {{ viewServiceData.type }}
              </v-chip>
            </div>
          </div>
          
          <v-divider class="my-4"></v-divider>
          
          <v-list class="bg-transparent">
            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="salon-dark">mdi-scissors-cutting</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Name</v-list-item-title>
              <v-list-item-subtitle class="text-subtitle-1">{{ viewServiceData.name }}</v-list-item-subtitle>
            </v-list-item>
            
            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="salon-dark">mdi-tag</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Type</v-list-item-title>
              <v-list-item-subtitle>
                <v-chip color="salon-light" size="small">
                  {{ viewServiceData.type }}
                </v-chip>
              </v-list-item-subtitle>
            </v-list-item>
            
            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="salon-dark">mdi-currency-usd</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Price</v-list-item-title>
              <v-list-item-subtitle class="text-subtitle-1 text-salon-dark font-weight-bold">
                ${{ viewServiceData.price }}
              </v-list-item-subtitle>
            </v-list-item>
            
            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="salon-dark">mdi-package-variant-closed</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Stock Level</v-list-item-title>
              <v-list-item-subtitle class="text-subtitle-1 text-salon-dark font-weight-bold">
                {{ viewServiceData.stock }} units
              </v-list-item-subtitle>
            </v-list-item>
            
            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="grey">mdi-calendar</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Date Added</v-list-item-title>
              <v-list-item-subtitle class="text-subtitle-1">{{ formatDate(viewServiceData.createdAt) }}</v-list-item-subtitle>
            </v-list-item>
          </v-list>
        </v-card-text>
      </v-card>
    </v-dialog>

    <!-- Snackbar -->
    <v-snackbar v-model="snackbar" :color="snackbarColor" location="top right" timeout="3000">
      <div class="d-flex align-center">
        <v-icon class="mr-2">{{ getSnackbarIcon(snackbarColor) }}</v-icon>
        {{ snackbarText }}
      </div>
      <template v-slot:actions>
        <v-btn icon @click="snackbar = false" color="white" variant="text" size="small">
          <v-icon>mdi-close</v-icon>
        </v-btn>
      </template>
    </v-snackbar>

  </div>
</template>

<script setup>
const config = useRuntimeConfig()

const services = ref([])
const loading = ref(false)
const creating = ref(false)
const updating = ref(false)

const createServiceDialog = ref(false)
const editServiceDialog = ref(false)
const viewServiceDialog = ref(false)

const createForm = ref(null)
const editForm = ref(null)
const serviceName = ref("")
const serviceType = ref("Hair")
const servicePrice = ref(0)
const serviceStock = ref(0)
const editServiceData = ref({})
const viewServiceData = ref({})

const snackbar = ref(false)
const snackbarColor = ref("")
const snackbarText = ref("")

const types = ['Hair', 'Nail', 'Spa', 'Massage', 'Product', 'Other']

const headers = [
  { title: "Name", key: "name", sortable: true },
  { title: "Type", key: "type", sortable: true },
  { title: "Price", key: "price", sortable: true },
  { title: "Stock", key: "stock", sortable: true },
  { title: "Date Added", key: "createdAt", sortable: true },
  { title: "Actions", key: "actions", sortable: false, align: "center" },
]

const getSnackbarIcon = (color) => color === 'success' ? 'mdi-check-circle' : color === 'error' ? 'mdi-alert-circle' : 'mdi-alert'
const formatDate = (dateString) => dateString ? new Date(dateString).toLocaleDateString('en-US', { year:'numeric', month:'short', day:'numeric' }) : 'N/A'

const getServices = async () => {
  loading.value = true
  try {
    const res = await $fetch(`${config.public.baseUrl}/api/services`)
    if (res && res.data) {
      services.value = res.data.map(s => {
        const attr = s.attributes || s
        return { id: s.id, documentId: s.documentId || s.id, name: attr.name || 'No Name', type: attr.type || 'Other', price: attr.price || 0, stock: attr.stock || 0, createdAt: attr.createdAt || s.createdAt }
      })
    }
  } catch (err) { showMessage("Error loading services", "error"); console.log(err) }
  finally { loading.value = false }
}

const createService = async () => {
  if (!createForm.value) return
  const { valid } = await createForm.value.validate()
  if (!valid) return
  creating.value = true
  try {
    const payload = { data: { name: serviceName.value, type: serviceType.value, price: servicePrice.value, stock: serviceStock.value } }
    await $fetch(`${config.public.baseUrl}/api/services`, { method: "POST", body: payload })
    showMessage("Service added!", "success")
    getServices()
    createServiceDialog.value = false
    resetCreateForm()
  } catch (err) { showMessage("Error creating service", "error"); console.log(err) }
  finally { creating.value = false }
}

const viewService = (s) => { viewServiceData.value = {...s}; viewServiceDialog.value = true }
const editService = (s) => { editServiceData.value = {...s}; editServiceDialog.value = true }

const updateService = async () => {
  if (!editForm.value) return
  const { valid } = await editForm.value.validate()
  if (!valid) return
  updating.value = true
  try {
    const id = editServiceData.value.documentId || editServiceData.value.id
    const payload = { data: { name: editServiceData.value.name, type: editServiceData.value.type, price: editServiceData.value.price, stock: editServiceData.value.stock } }
    await $fetch(`${config.public.baseUrl}/api/services/${id}`, { method: "PUT", body: payload })
    showMessage("Service updated!", "success")
    getServices()
    editServiceDialog.value = false
  } catch (err) { showMessage("Error updating service", "error"); console.log(err) }
  finally { updating.value = false }
}

const deleteService = async (s) => {
  if (!confirm(`Delete "${s.name}"?`)) return
  try {
    const id = s.documentId || s.id
    await $fetch(`${config.public.baseUrl}/api/services/${id}`, { method: "DELETE" })
    showMessage("Service deleted!", "success")
    getServices()
  } catch (err) { showMessage("Error deleting service", "error"); console.log(err) }
}

const resetCreateForm = () => { serviceName.value = ""; serviceType.value = "Hair"; servicePrice.value = 0; serviceStock.value = 0; createForm.value?.reset() }
const showMessage = (msg, color="success") => { snackbarText.value=msg; snackbarColor.value=color; snackbar.value=true }

onMounted(() => getServices())
</script>

<style scoped>
.text-salon-dark { color: #4A148C !important; }
.text-salon-medium { color: #7B1FA2 !important; }
.text-salon-light { color: #E1BEE7 !important; }
.bg-salon-medium { background-color: #7B1FA2 !important; }
.bg-salon-light { background-color: #F3E5F5 !important; }

.gap-1 { gap: 4px; }
.gap-2 { gap: 8px; }

.salon-avatar {
  width: 64px; height: 64px; border-radius: 16px;
  background: linear-gradient(135deg, #F3E5F5 0%, #E1BEE7 100%);
  display:flex; align-items:center; justify-content:center;
}

.rounded-lg { border-radius: 12px !important; }
.v-data-table { border-radius: 12px; overflow: hidden; }
.v-btn--variant-text:hover { background-color: rgba(123, 31, 162, 0.1); }
.v-list-item { border-radius: 8px; margin: 4px 0; }
.v-list-item:hover { background-color: rgba(0,0,0,0.02); }

.action-btn {
  text-transform: none;
  font-weight: 500;
  letter-spacing: normal;
}

.action-btn:hover {
  background-color: rgba(123, 31, 162, 0.08) !important;
}
</style>