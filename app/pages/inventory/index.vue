<template>
  <div>
    <!-- Header -->
    <div class="d-flex justify-space-between align-center mb-6">
      <!-- Header -->
<div class="d-flex justify-space-between align-center mb-6">
  <div class="flex-grow-1 text-center">
    <h1 class="text-h4 font-weight-bold text-salon-dark">Salon Inventory</h1>
    <p class="text-subtitle-1 text-salon-medium">Manage salon products and stock</p>
  </div>
</div>
      <v-btn 
        color="salon-medium" 
        @click="createInventoryDialog = true" 
        prepend-icon="mdi-plus"
        rounded="lg"
        size="large"
      >
        Add Item
      </v-btn>
    </div>

    <!-- Inventory Table -->
    <v-card class="pa-4 rounded-lg" elevation="2">
      <v-card-title class="pa-0 pb-4">
        <div class="d-flex align-center">
          <v-icon color="salon-dark" class="mr-2">mdi-menu</v-icon>
          <span class="text-h6">Inventory Items</span>
          <v-chip color="salon-light" text-color="salon-dark" class="ml-3" size="small">
            {{ inventory.length }} items
          </v-chip>
        </div>
      </v-card-title>
      
      <v-data-table 
        :items="inventory" 
        :headers="headers" 
        :loading="loading"
        class="elevation-1 rounded-lg"
      >
        <template v-slot:loading>
          <div class="text-center py-8">
            <v-progress-circular indeterminate color="salon-dark" size="48"></v-progress-circular>
            <div class="mt-4 text-subtitle-1">Loading inventory...</div>
          </div>
        </template>
        
        <template v-slot:[`item.price`]="{ item }">
          <div class="font-weight-bold text-salon-dark">${{ item.price }}</div>
        </template>
        
        <template v-slot:[`item.stock`]="{ item }">
          <div class="text-center font-weight-medium">
            {{ item.stock }}
          </div>
        </template>
        
        <template v-slot:[`item.actions`]="{ item }">
          <div class="d-flex gap-2">
            <v-btn 
              color="salon-medium" 
              size="small" 
              variant="text"
              @click="viewInventory(item)"
              prepend-icon="mdi-eye-outline"
              class="action-btn"
            >
              View
            </v-btn>
            <v-btn 
              color="salon-medium" 
              size="small" 
              variant="text"
              @click="editInventory(item)"
              prepend-icon="mdi-pencil-outline"
              class="action-btn"
            >
              Edit
            </v-btn>
            <v-btn 
              color="salon-medium" 
              size="small" 
              variant="text"
              @click="deleteInventory(item)"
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
    <v-dialog width="500" v-model="createInventoryDialog" persistent>
      <v-card class="rounded-lg">
        <v-toolbar color="salon-medium" class="rounded-t-lg">
          <v-toolbar-title class="text-white">
            <v-icon start color="white">mdi-plus</v-icon>
            Add Item
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn icon @click="createInventoryDialog=false" color="white" variant="text">
            <v-icon>mdi-close</v-icon>
          </v-btn>
        </v-toolbar>

        <v-card-text class="pa-6">
          <v-form class="pt-3 pb-2" ref="createForm">
            <v-text-field 
              v-model="inventoryName" 
              label="Item Name" 
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-package-variant-closed"
              class="mb-4"
            ></v-text-field>
            
            <v-select
              v-model="inventoryType"
              :items="types"
              label="Type"
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-shape"
              class="mb-4"
            ></v-select>
            
            <v-row>
              <v-col cols="6">
                <v-text-field 
                  v-model.number="inventoryPrice" 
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
                  v-model.number="inventoryStock" 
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
                @click="createInventoryDialog=false" 
                variant="outlined" 
                color="grey" 
                class="flex-grow-1"
                rounded="lg"
              >
                Cancel
              </v-btn>
              <v-btn 
                @click="createInventory()" 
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
    <v-dialog width="500" v-model="editInventoryDialog" persistent>
      <v-card class="rounded-lg">
        <v-toolbar color="salon-medium" class="rounded-t-lg">
          <v-toolbar-title class="text-white">
            <v-icon start color="white">mdi-pencil</v-icon>
            Edit Item
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn icon @click="editInventoryDialog = false" color="white" variant="text">
            <v-icon>mdi-close</v-icon>
          </v-btn>
        </v-toolbar>
        <v-card-text class="pa-6">
          <v-form class="pt-3 pb-2" ref="editForm">
            <v-text-field 
              v-model="editInventoryData.name" 
              label="Item Name" 
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-package-variant-closed"
              class="mb-4"
            ></v-text-field>
            
            <v-select
              v-model="editInventoryData.type"
              :items="types"
              label="Type"
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-shape"
              class="mb-4"
            ></v-select>
            
            <v-row>
              <v-col cols="6">
                <v-text-field 
                  v-model.number="editInventoryData.price" 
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
                  v-model.number="editInventoryData.stock" 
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
                @click="editInventoryDialog = false" 
                variant="outlined" 
                color="grey" 
                class="flex-grow-1"
                rounded="lg"
              >
                Cancel
              </v-btn>
              <v-btn 
                @click="updateInventory()" 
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
    <v-dialog width="500" v-model="viewInventoryDialog">
      <v-card class="rounded-lg">
        <v-toolbar color="salon-medium" class="rounded-t-lg">
          <v-toolbar-title class="text-white">
            <v-icon start color="white">mdi-information</v-icon>
            Item Details
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn icon @click="viewInventoryDialog = false" color="white" variant="text">
            <v-icon>mdi-close</v-icon>
          </v-btn>
        </v-toolbar>
        <v-card-text class="pa-6">
          <div class="d-flex align-center mb-6">
            <div class="inventory-avatar">
              <v-icon size="48" color="salon-dark">mdi-package-variant-closed</v-icon>
            </div>
            <div class="ml-4">
              <div class="text-h5 font-weight-bold">{{ viewInventoryData.name }}</div>
              <v-chip color="salon-light" text-color="salon-dark" size="small">
                {{ viewInventoryData.type }}
              </v-chip>
            </div>
          </div>
          
          <v-divider class="my-4"></v-divider>
          
          <v-list class="bg-transparent">
            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="salon-dark">mdi-package-variant-closed</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Item Name</v-list-item-title>
              <v-list-item-subtitle class="text-subtitle-1">{{ viewInventoryData.name }}</v-list-item-subtitle>
            </v-list-item>
            
            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="salon-dark">mdi-shape</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Type</v-list-item-title>
              <v-list-item-subtitle>
                <v-chip color="salon-light" size="small">
                  {{ viewInventoryData.type }}
                </v-chip>
              </v-list-item-subtitle>
            </v-list-item>
            
            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="salon-dark">mdi-currency-usd</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Price</v-list-item-title>
              <v-list-item-subtitle class="text-subtitle-1 text-salon-dark font-weight-bold">
                ${{ viewInventoryData.price }}
              </v-list-item-subtitle>
            </v-list-item>
            
            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="salon-dark">mdi-package-variant-closed</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Stock Level</v-list-item-title>
              <v-list-item-subtitle class="text-subtitle-1 text-salon-dark font-weight-bold">
                {{ viewInventoryData.stock }} units
              </v-list-item-subtitle>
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
        <v-btn icon @click="snackbar=false" color="white" variant="text" size="small">
          <v-icon>mdi-close</v-icon>
        </v-btn>
      </template>
    </v-snackbar>
  </div>
</template>

<script setup>
const config = useRuntimeConfig()

// Reactive state
const inventory = ref([])
const loading = ref(false)
const creating = ref(false)
const updating = ref(false)
const createInventoryDialog = ref(false)
const editInventoryDialog = ref(false)
const viewInventoryDialog = ref(false)
const createForm = ref(null)
const editForm = ref(null)
const inventoryName = ref("")
const inventoryType = ref("Product")
const inventoryPrice = ref(0)
const inventoryStock = ref(0)
const editInventoryData = ref({})
const viewInventoryData = ref({})
const snackbar = ref(false)
const snackbarColor = ref("")
const snackbarText = ref("")

const types = ['Product','Tool','Accessory']
const headers = [
  { title:"Name", key:"name", sortable:true },
  { title:"Type", key:"type", sortable:true },
  { title:"Price", key:"price", sortable:true },
  { title:"Stock", key:"stock", sortable:true },
  { title:"Actions", key:"actions", sortable:false, align:"center" }
]

const getSnackbarIcon = (color) => color === 'success' ? 'mdi-check-circle' : color === 'error' ? 'mdi-alert-circle' : 'mdi-alert'

const showMessage = (msg, color="success") => { 
  snackbarText.value = msg; 
  snackbarColor.value = color; 
  snackbar.value = true 
}

const getInventory = async () => {
  loading.value = true
  try {
    // CHANGED: from /api/inventory to /api/inventories
    const res = await $fetch(`${config.public.baseUrl}/api/inventories`)
    if (res?.data) {
      inventory.value = res.data.map(i => {
        const attr = i.attributes || i
        return {
          id: i.id,
          documentId: i.documentId || i.id,
          name: attr.name || 'No Name',
          type: attr.type || 'Product',
          price: attr.price || 0,
          stock: attr.stock || 0
        }
      })
    } else {
      inventory.value = []
    }
  } catch(err) {
    console.log(err)
    showMessage("Error loading inventory", "error")
    inventory.value = []
  } finally {
    loading.value = false
  }
}

const createInventory = async () => {
  if (!createForm.value) return
  const { valid } = await createForm.value.validate()
  if (!valid) return
  creating.value = true
  try {
    const payload = { 
      data: { 
        name: inventoryName.value, 
        type: inventoryType.value, 
        price: inventoryPrice.value, 
        stock: inventoryStock.value 
      } 
    }
    // CHANGED: from /api/inventory to /api/inventories
    await $fetch(`${config.public.baseUrl}/api/inventories`, { method: "POST", body: payload })
    showMessage("Item added!", "success")
    getInventory()
    createInventoryDialog.value = false
    resetCreateForm()
  } catch (err) { 
    showMessage("Error creating item", "error"); 
    console.log(err) 
  } finally { 
    creating.value = false 
  }
}

const viewInventory = (item) => { 
  viewInventoryData.value = {...item}; 
  viewInventoryDialog.value = true 
}

const editInventory = (item) => { 
  editInventoryData.value = {...item}; 
  editInventoryDialog.value = true 
}

const updateInventory = async () => {
  if (!editForm.value) return
  const { valid } = await editForm.value.validate()
  if (!valid) return
  updating.value = true
  try {
    const id = editInventoryData.value.documentId || editInventoryData.value.id
    const payload = { 
      data: { 
        name: editInventoryData.value.name, 
        type: editInventoryData.value.type, 
        price: editInventoryData.value.price, 
        stock: editInventoryData.value.stock 
      } 
    }
    // CHANGED: from /api/inventory to /api/inventories
    await $fetch(`${config.public.baseUrl}/api/inventories/${id}`, { method: "PUT", body: payload })
    showMessage("Item updated!", "success")
    getInventory()
    editInventoryDialog.value = false
  } catch (err) { 
    showMessage("Error updating item", "error"); 
    console.log(err) 
  } finally { 
    updating.value = false 
  }
}

const deleteInventory = async (item) => {
  if (!confirm(`Delete "${item.name}"?`)) return
  try {
    const id = item.documentId || item.id
    // CHANGED: from /api/inventory to /api/inventories
    await $fetch(`${config.public.baseUrl}/api/inventories/${id}`, { method: "DELETE" })
    showMessage("Item deleted!", "success")
    getInventory()
  } catch (err) { 
    showMessage("Error deleting item", "error"); 
    console.log(err) 
  }
}

const resetCreateForm = () => { 
  inventoryName.value = ""; 
  inventoryType.value = "Product"; 
  inventoryPrice.value = 0; 
  inventoryStock.value = 0; 
  createForm.value?.reset() 
}

onMounted(() => getInventory())
</script>

<style scoped>
.text-salon-dark { color: #4A148C !important; }
.text-salon-medium { color: #7B1FA2 !important; }
.text-salon-light { color: #E1BEE7 !important; }
.bg-salon-medium { background-color: #7B1FA2 !important; }
.bg-salon-light { background-color: #F3E5F5 !important; }

.gap-1 { gap: 4px; }
.gap-2 { gap: 8px; }

.inventory-avatar {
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