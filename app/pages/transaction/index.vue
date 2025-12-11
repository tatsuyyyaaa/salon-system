<template>
  <div>
    <!-- Header -->
    <div class="d-flex justify-space-between align-center mb-6">
      <div>
        <h1 class="text-h4 font-weight-bold text-salon-dark">Salon Transactions</h1>
        <p class="text-subtitle-1 text-salon-medium"> Track payments and service transactions</p>
      </div>
      <v-btn 
        color="salon-medium" 
        @click="createTransactionDialog = true" 
        prepend-icon="mdi-plus"
        rounded="lg"
        size="large"
      >
        Add Transaction
      </v-btn>
    </div>

    <!-- Transactions Table -->
    <v-card class="pa-4 rounded-lg" elevation="2">
      <v-card-title class="pa-0 pb-4">
        <div class="d-flex align-center">
          <v-icon color="salon-dark" class="mr-2">mdi-menu</v-icon>
          <span class="text-h6">Transaction Records</span>
          <v-chip color="salon-light" text-color="salon-dark" class="ml-3" size="small">
            {{ transactions.length }} records
          </v-chip>
        </div>
      </v-card-title>

      <v-data-table
        :items="transactions"
        :headers="headers"
        :loading="loading"
        class="elevation-1 rounded-lg"
      >
        <template v-slot:loading>
          <div class="text-center py-8">
            <v-progress-circular indeterminate color="salon-dark" size="48"></v-progress-circular>
            <div class="mt-4 text-subtitle-1">Loading transactions...</div>
          </div>
        </template>

        <template v-slot:[`item.amount`]="{ item }">
          <div class="font-weight-bold text-salon-dark">${{ item.amount }}</div>
        </template>

        <template v-slot:[`item.date`]="{ item }">
          <div class="text-caption text-medium-emphasis">{{ formatDate(item.date) }}</div>
        </template>

        <template v-slot:[`item.actions`]="{ item }">
          <div class="d-flex gap-2">
            <v-btn 
              color="salon-medium" 
              size="small" 
              variant="text"
              @click="viewTransaction(item)"
              prepend-icon="mdi-eye-outline"
              class="action-btn"
            >
              View
            </v-btn>
            <v-btn 
              color="salon-medium" 
              size="small" 
              variant="text"
              @click="editTransaction(item)"
              prepend-icon="mdi-pencil-outline"
              class="action-btn"
            >
              Edit
            </v-btn>
            <v-btn 
              color="salon-medium" 
              size="small" 
              variant="text"
              @click="deleteTransaction(item)"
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
    <v-dialog width="500" v-model="createTransactionDialog" persistent>
      <v-card class="rounded-lg">
        <v-toolbar color="salon-medium" class="rounded-t-lg">
          <v-toolbar-title class="text-white">
            <v-icon start color="white">mdi-plus</v-icon>
            Add Transaction
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn icon @click="createTransactionDialog=false" color="white" variant="text">
            <v-icon>mdi-close</v-icon>
          </v-btn>
        </v-toolbar>

        <v-card-text class="pa-6">
          <v-form class="pt-3 pb-2" ref="createForm">
            <v-text-field 
              v-model="transactionClient" 
              label="Client Name" 
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-account"
              class="mb-4"
            ></v-text-field>
            
            <v-select
              v-model="transactionService"
              :items="services"
              label="Service"
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-scissors-cutting"
              class="mb-4"
            ></v-select>
            
            <v-text-field 
              v-model.number="transactionAmount" 
              label="Amount ($)" 
              type="number" 
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-currency-usd"
              class="mb-4"
            ></v-text-field>
            
            <v-text-field 
              v-model="transactionDate" 
              label="Date" 
              type="date" 
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-calendar"
              class="mb-6"
            ></v-text-field>

            <div class="d-flex gap-2">
              <v-btn 
                @click="createTransactionDialog=false" 
                variant="outlined" 
                color="grey" 
                class="flex-grow-1"
                rounded="lg"
              >
                Cancel
              </v-btn>
              <v-btn 
                @click="createTransaction()" 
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
    <v-dialog width="500" v-model="editTransactionDialog" persistent>
      <v-card class="rounded-lg">
        <v-toolbar color="salon-medium" class="rounded-t-lg">
          <v-toolbar-title class="text-white">
            <v-icon start color="white">mdi-pencil</v-icon>
            Edit Transaction
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn icon @click="editTransactionDialog=false" color="white" variant="text">
            <v-icon>mdi-close</v-icon>
          </v-btn>
        </v-toolbar>

        <v-card-text class="pa-6">
          <v-form class="pt-3 pb-2" ref="editForm">
            <v-text-field 
              v-model="editTransactionData.client" 
              label="Client Name" 
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-account"
              class="mb-4"
            ></v-text-field>
            
            <v-select
              v-model="editTransactionData.service"
              :items="services"
              label="Service"
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-scissors-cutting"
              class="mb-4"
            ></v-select>
            
            <v-text-field 
              v-model.number="editTransactionData.amount" 
              label="Amount ($)" 
              type="number" 
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-currency-usd"
              class="mb-4"
            ></v-text-field>
            
            <v-text-field 
              v-model="editTransactionData.date" 
              label="Date" 
              type="date" 
              required
              variant="outlined"
              density="comfortable"
              prepend-inner-icon="mdi-calendar"
              class="mb-6"
            ></v-text-field>

            <div class="d-flex gap-2">
              <v-btn 
                @click="editTransactionDialog=false" 
                variant="outlined" 
                color="grey" 
                class="flex-grow-1"
                rounded="lg"
              >
                Cancel
              </v-btn>
              <v-btn 
                @click="updateTransaction()" 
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
    <v-dialog width="500" v-model="viewTransactionDialog">
      <v-card class="rounded-lg">
        <v-toolbar color="salon-medium" class="rounded-t-lg">
          <v-toolbar-title class="text-white">
            <v-icon start color="white">mdi-information</v-icon>
            Transaction Details
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn icon @click="viewTransactionDialog=false" color="white" variant="text">
            <v-icon>mdi-close</v-icon>
          </v-btn>
        </v-toolbar>

        <v-card-text class="pa-6">
          <div class="d-flex align-center mb-6">
            <div class="transaction-avatar">
              <v-icon size="48" color="salon-dark">mdi-cash</v-icon>
            </div>
            <div class="ml-4">
              <div class="text-h5 font-weight-bold">{{ viewTransactionData.client }}</div>
              <v-chip color="salon-light" text-color="salon-dark" size="small">
                {{ viewTransactionData.service }}
              </v-chip>
            </div>
          </div>
          
          <v-divider class="my-4"></v-divider>
          
          <v-list class="bg-transparent">
            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="salon-dark">mdi-account</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Client</v-list-item-title>
              <v-list-item-subtitle class="text-subtitle-1">{{ viewTransactionData.client }}</v-list-item-subtitle>
            </v-list-item>

            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="salon-dark">mdi-scissors-cutting</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Service</v-list-item-title>
              <v-list-item-subtitle class="text-subtitle-1">{{ viewTransactionData.service }}</v-list-item-subtitle>
            </v-list-item>

            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="salon-dark">mdi-currency-usd</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Amount</v-list-item-title>
              <v-list-item-subtitle class="text-subtitle-1 text-salon-dark font-weight-bold">
                ${{ viewTransactionData.amount }}
              </v-list-item-subtitle>
            </v-list-item>

            <v-list-item class="px-0">
              <template v-slot:prepend>
                <v-icon color="grey">mdi-calendar</v-icon>
              </template>
              <v-list-item-title class="font-weight-medium">Date</v-list-item-title>
              <v-list-item-subtitle class="text-subtitle-1">{{ formatDate(viewTransactionData.date) }}</v-list-item-subtitle>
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
const transactions = ref([])
const loading = ref(false)
const creating = ref(false)
const updating = ref(false)

const createTransactionDialog = ref(false)
const editTransactionDialog = ref(false)
const viewTransactionDialog = ref(false)
const createForm = ref(null)
const editForm = ref(null)

const transactionClient = ref("")
const transactionService = ref("Haircut")
const transactionAmount = ref(0)
const transactionDate = ref("")

const editTransactionData = ref({})
const viewTransactionData = ref({})

const snackbar = ref(false)
const snackbarColor = ref("")
const snackbarText = ref("")

const services = ['Haircut','Color','Manicure','Pedicure','Facial']

const headers = [
  { title: "Client", key: "client", sortable: true },
  { title: "Service", key: "service", sortable: true },
  { title: "Amount", key: "amount", sortable: true },
  { title: "Date", key: "date", sortable: true },
  { title: "Actions", key: "actions", sortable: false, align: "center" }
]

const getSnackbarIcon = color => color === 'success' ? 'mdi-check-circle' : color === 'error' ? 'mdi-alert-circle' : 'mdi-alert'
const formatDate = dateString => dateString ? new Date(dateString).toLocaleDateString('en-US', { year:'numeric', month:'short', day:'numeric' }) : 'N/A'

const getTransactions = async () => {
  loading.value = true
  try {
    const res = await $fetch(`${config.public.baseUrl}/api/transactions`)
    if(res?.data) {
      transactions.value = res.data.map(t => {
        const a = t.attributes || t
        return { 
          id: t.id, 
          documentId: t.documentId || t.id, 
          client: a.client || 'N/A', 
          service: a.service || 'N/A', 
          amount: a.amount || 0, 
          date: a.date || t.createdAt 
        }
      })
    } else {
      transactions.value = []
    }
  } catch(err){ 
    console.log(err); 
    showMessage("Error loading transactions","error") 
    transactions.value = []
  }
  finally { loading.value = false }
}

const createTransaction = async () => {
  if(!createForm.value) return
  const { valid } = await createForm.value.validate(); 
  if(!valid) return
  creating.value = true
  try {
    const payload = { 
      data: { 
        client: transactionClient.value, 
        service: transactionService.value, 
        amount: transactionAmount.value, 
        date: transactionDate.value 
      } 
    }
    await $fetch(`${config.public.baseUrl}/api/transactions`, { method: "POST", body: payload })
    showMessage("Transaction added!","success"); 
    getTransactions(); 
    createTransactionDialog.value = false
  } catch(err){ 
    console.log(err); 
    showMessage("Error creating transaction","error") 
  }
  finally { creating.value = false }
}

const viewTransaction = t => { 
  viewTransactionData.value = {...t}; 
  viewTransactionDialog.value = true 
}

const editTransaction = t => { 
  editTransactionData.value = {...t}; 
  editTransactionDialog.value = true 
}

const updateTransaction = async () => {
  if(!editForm.value) return
  const { valid } = await editForm.value.validate(); 
  if(!valid) return
  updating.value = true
  try {
    const id = editTransactionData.value.documentId || editTransactionData.value.id
    const payload = { 
      data: { 
        client: editTransactionData.value.client, 
        service: editTransactionData.value.service, 
        amount: editTransactionData.value.amount, 
        date: editTransactionData.value.date 
      } 
    }
    await $fetch(`${config.public.baseUrl}/api/transactions/${id}`, { method: "PUT", body: payload })
    showMessage("Transaction updated!","success"); 
    getTransactions(); 
    editTransactionDialog.value = false
  } catch(err){ 
    console.log(err); 
    showMessage("Error updating transaction","error") 
  }
  finally { updating.value = false }
}

const deleteTransaction = async t => {
  if(!confirm(`Delete transaction for "${t.client}"?`)) return
  try {
    const id = t.documentId || t.id
    await $fetch(`${config.public.baseUrl}/api/transactions/${id}`, { method: "DELETE" })
    showMessage("Transaction deleted!","success"); 
    getTransactions()
  } catch(err){ 
    console.log(err); 
    showMessage("Error deleting transaction","error") 
  }
}

const showMessage = (msg, color="success") => { 
  snackbarText.value = msg; 
  snackbarColor.value = color; 
  snackbar.value = true 
}

onMounted(() => getTransactions())
</script>

<style scoped>
.text-salon-dark { color: #4A148C !important; }
.text-salon-medium { color: #7B1FA2 !important; }
.text-salon-light { color: #E1BEE7 !important; }
.bg-salon-medium { background-color: #7B1FA2 !important; }
.bg-salon-light { background-color: #F3E5F5 !important; }

.gap-1 { gap: 4px; }
.gap-2 { gap: 8px; }

.transaction-avatar {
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