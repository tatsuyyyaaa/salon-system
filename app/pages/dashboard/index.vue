<template>
  <div>
    <!-- Header -->
    <div class="mb-6 d-flex flex-column align-center text-center">
  <h1 class="text-h3 font-weight-black text-salon-dark mb-1">Salon Dashboard</h1>
  <p class="text-subtitle-1 text-salon-medium">Good morning! Here's your salon overview.</p>
</div>

    <!-- Quick Stats -->
    <div class="quick-stats mb-8">
      <div class="d-flex align-center flex-wrap gap-3">
        <v-card class="stat-mini" color="salon-light" flat>
          <div class="d-flex align-center pa-3">
            <v-icon color="salon-dark" class="mr-2">mdi-scissors-cutting</v-icon>
            <div>
              <div class="text-h5 font-weight-bold text-salon-dark">{{ stats.totalServices || 0 }}</div>
              <div class="text-caption text-salon-medium">Services</div>
            </div>
          </div>
        </v-card>

        <v-card class="stat-mini" color="salon-light" flat>
          <div class="d-flex align-center pa-3">
            <v-icon color="teal" class="mr-2">mdi-cash</v-icon>
            <div>
              <div class="text-h5 font-weight-bold text-salon-dark">${{ stats.totalRevenue || '0' }}</div>
              <div class="text-caption text-salon-medium">Total Revenue</div>
            </div>
          </div>
        </v-card>

        <v-card class="stat-mini" color="salon-light" flat>
          <div class="d-flex align-center pa-3">
            <v-icon color="purple" class="mr-2">mdi-account</v-icon>
            <div>
              <div class="text-h5 font-weight-bold text-salon-dark">{{ stats.totalClients || 0 }}</div>
              <div class="text-caption text-salon-medium">Total Clients</div>
            </div>
          </div>
        </v-card>

        <v-card class="stat-mini" color="salon-light" flat>
          <div class="d-flex align-center pa-3">
            <v-icon color="orange" class="mr-2">mdi-package-variant</v-icon>
            <div>
              <div class="text-h5 font-weight-bold text-salon-dark">{{ stats.totalInventory || 0 }}</div>
              <div class="text-caption text-salon-medium">Inventory Items</div>
            </div>
          </div>
        </v-card>
      </div>
    </div>

    <!-- Quick Actions - Only 3 Modules -->
    <div class="mb-8">
      <v-card elevation="0">
        <v-card-title class="pa-4 pb-2">
          <div class="d-flex align-center">
            <v-icon color="salon-dark" class="mr-2">mdi-lightning-bolt</v-icon>
            <span class="text-h6 font-weight-bold">Quick Actions</span>
          </div>
        </v-card-title>
        <v-card-text class="pa-4 pt-0">
          <div class="d-flex flex-wrap gap-4 justify-center">
            <!-- Services Module -->
            <v-card class="quick-action-card" elevation="2" @click="navigateTo('/services')">
              <div class="pa-4 text-center">
                <v-icon size="48" color="salon-dark" class="mb-3">mdi-scissors-cutting</v-icon>
                <div class="text-h6 font-weight-bold text-salon-dark mb-1">Services</div>
                <div class="text-caption text-salon-medium">Manage salon services</div>
                <v-btn color="salon-medium" class="mt-3" size="small" rounded="lg" prepend-icon="mdi-view-list">
                  View Services
                </v-btn>
              </div>
            </v-card>

            <!-- Inventory Module -->
            <v-card class="quick-action-card" elevation="2" @click="navigateTo('/inventory')">
              <div class="pa-4 text-center">
                <v-icon size="48" color="salon-dark" class="mb-3">mdi-package-variant</v-icon>
                <div class="text-h6 font-weight-bold text-salon-dark mb-1">Inventory</div>
                <div class="text-caption text-salon-medium">Manage products & stock</div>
                <v-btn color="salon-medium" class="mt-3" size="small" rounded="lg" prepend-icon="mdi-format-list-bulleted">
                  View Inventory
                </v-btn>
              </div>
            </v-card>

            <!-- Transactions Module -->
            <v-card class="quick-action-card" elevation="2" @click="navigateTo('/transaction')">
              <div class="pa-4 text-center">
                <v-icon size="48" color="salon-dark" class="mb-3">mdi-cash</v-icon>
                <div class="text-h6 font-weight-bold text-salon-dark mb-1">Transactions</div>
                <div class="text-caption text-salon-medium">Track payments</div>
                <v-btn color="salon-medium" class="mt-3" size="small" rounded="lg" prepend-icon="mdi-chart-line">
                  View Transactions
                </v-btn>
              </div>
            </v-card>
          </div>
        </v-card-text>
      </v-card>
    </div>

    <!-- Recent Updates Section -->
    <div class="mb-6">
      <v-card elevation="0">
        <v-card-title class="pa-4 pb-2">
          <div class="d-flex align-center">
            <v-icon color="salon-dark" class="mr-2">mdi-update</v-icon>
            <span class="text-h6 font-weight-bold">Recent Updates</span>
          </div>
        </v-card-title>
        <v-card-text class="pa-4 pt-0">
          <div v-if="recentUpdates.length === 0" class="text-center py-8">
            <v-icon size="48" color="salon-light" class="mb-3">mdi-history</v-icon>
            <div class="text-subtitle-1 text-salon-medium">No recent updates</div>
          </div>
          <div v-else class="recent-updates">
            <div v-for="update in recentUpdates" :key="update.id" class="update-item pa-3 mb-2 rounded-lg">
              <div class="d-flex align-center">
                <v-avatar :color="getUpdateColor(update.type)" size="40" class="mr-3">
                  <v-icon color="white">{{ getUpdateIcon(update.type) }}</v-icon>
                </v-avatar>
                <div class="flex-grow-1">
                  <div class="font-weight-bold text-salon-dark">{{ update.title }}</div>
                  <div class="text-caption text-salon-medium">{{ update.description }}</div>
                </div>
                <div class="text-caption text-salon-light ml-2">{{ update.time }}</div>
              </div>
            </div>
          </div>
        </v-card-text>
      </v-card>
    </div>

    <!-- Quick Stats Summary -->
    <div>
      <v-card elevation="0">
        <v-card-title class="pa-4 pb-2">
          <div class="d-flex align-center">
            <v-icon color="salon-dark" class="mr-2">mdi-chart-bar</v-icon>
            <span class="text-h6 font-weight-bold">Quick Stats</span>
          </div>
        </v-card-title>
        <v-card-text class="pa-4 pt-0">
          <div class="d-flex flex-wrap gap-4">
            <div class="stat-box pa-4 rounded-lg">
              <div class="text-h5 font-weight-bold text-salon-dark">{{ stats.totalServices || 0 }}</div>
              <div class="text-caption text-salon-medium">Total Services</div>
            </div>
            <div class="stat-box pa-4 rounded-lg">
              <div class="text-h5 font-weight-bold text-salon-dark">${{ stats.totalRevenue || '0' }}</div>
              <div class="text-caption text-salon-medium">Total Revenue</div>
            </div>
            <div class="stat-box pa-4 rounded-lg">
              <div class="text-h5 font-weight-bold text-salon-dark">{{ stats.totalTransactions || 0 }}</div>
              <div class="text-caption text-salon-medium">Total Transactions</div>
            </div>
            <div class="stat-box pa-4 rounded-lg">
              <div class="text-h5 font-weight-bold text-salon-dark">{{ stats.totalInventory || 0 }}</div>
              <div class="text-caption text-salon-medium">Total Inventory</div>
            </div>
          </div>
        </v-card-text>
      </v-card>
    </div>
  </div>
</template>

<script setup>
const config = useRuntimeConfig()
const router = useRouter()

// Reactive state
const stats = ref({
  totalServices: 0,
  totalRevenue: 0,
  totalClients: 0,
  totalInventory: 0,
  totalTransactions: 0
})

const recentUpdates = ref([])

// Fetch all data
const fetchDashboardData = async () => {
  try {
    const updates = []
    
    // Fetch services
    const servicesRes = await $fetch(`${config.public.baseUrl}/api/services`)
    if (servicesRes?.data) {
      stats.value.totalServices = servicesRes.data.length
      
      // Add recent service updates
      servicesRes.data.slice(0, 3).forEach(s => {
        updates.push({
          id: s.id,
          type: 'service',
          title: 'Service Added',
          description: s.attributes?.name || 'New service',
          time: getTimeAgo(s.createdAt || s.attributes?.createdAt)
        })
      })
    }

    // Fetch transactions
    const transactionsRes = await $fetch(`${config.public.baseUrl}/api/transactions`)
    console.log('Transactions API Response:', transactionsRes) // Debug log
    
    if (transactionsRes?.data) {
      stats.value.totalTransactions = transactionsRes.data.length
      
      // FIXED: Proper revenue calculation
      let totalRevenue = 0
      transactionsRes.data.forEach(t => {
        // Check both Strapi v4 format and direct format
        const amount = t.attributes?.amount || t.amount
        console.log('Transaction data:', t, 'Amount found:', amount) // Debug log
        
        if (amount) {
          const numAmount = parseFloat(amount)
          if (!isNaN(numAmount)) {
            totalRevenue += numAmount
          }
        }
      })
      
      stats.value.totalRevenue = totalRevenue.toFixed(2)
      console.log('Total Revenue Calculated:', stats.value.totalRevenue) // Debug log
      
      // Get unique clients
      const clients = new Set()
      transactionsRes.data.forEach(t => {
        const client = t.attributes?.client || t.client
        if (client && client !== 'N/A') {
          clients.add(client)
        }
      })
      stats.value.totalClients = clients.size
      
      // Add recent transaction updates
      transactionsRes.data.slice(0, 3).forEach(t => {
        updates.push({
          id: t.id,
          type: 'transaction',
          title: 'Transaction Added',
          description: `${t.attributes?.client || t.client || 'Client'} - $${t.attributes?.amount || t.amount || 0}`,
          time: getTimeAgo(t.attributes?.date || t.date || t.createdAt)
        })
      })
    }

    // Fetch inventory
    const inventoryRes = await $fetch(`${config.public.baseUrl}/api/inventories`)
    if (inventoryRes?.data) {
      stats.value.totalInventory = inventoryRes.data.length
      
      // Add recent inventory updates
      inventoryRes.data.slice(0, 3).forEach(i => {
        updates.push({
          id: i.id,
          type: 'inventory',
          title: 'Inventory Added',
          description: i.attributes?.name || 'New inventory item',
          time: getTimeAgo(i.createdAt || i.attributes?.createdAt)
        })
      })
    }

    // Sort updates by time (newest first)
    recentUpdates.value = updates.sort((a, b) => new Date(b.time) - new Date(a.time)).slice(0, 5)
    
  } catch (err) {
    console.error('Error fetching dashboard data:', err)
  }
}

// Helper functions
const navigateTo = (path) => router.push(path)

const getTimeAgo = (dateString) => {
  if (!dateString) return 'Just now'
  const date = new Date(dateString)
  const now = new Date()
  const diffMs = now - date
  const diffMins = Math.floor(diffMs / 60000)
  
  if (diffMins < 1) return 'Just now'
  if (diffMins < 60) return `${diffMins} min ago`
  const diffHours = Math.floor(diffMins / 60)
  if (diffHours < 24) return `${diffHours} hours ago`
  return `${Math.floor(diffHours / 24)} days ago`
}

const getUpdateColor = (type) => {
  const colors = { 
    'service': '#4A148C', 
    'transaction': '#00796B', 
    'inventory': '#F57C00' 
  }
  return colors[type] || '#757575'
}

const getUpdateIcon = (type) => {
  const icons = { 
    'service': 'mdi-scissors-cutting', 
    'transaction': 'mdi-cash', 
    'inventory': 'mdi-package-variant' 
  }
  return icons[type] || 'mdi-update'
}

onMounted(() => {
  fetchDashboardData()
})
</script>

<style scoped>
.text-salon-dark { color: #4a148c; }
.text-salon-medium { color: #7b1fa2; }
.text-salon-light { color: #d1c4e9; }

.stat-mini { 
  flex: 1; 
  min-width: 160px; 
  border-radius: 12px !important; 
  transition: all 0.3s ease; 
}
.stat-mini:hover { 
  transform: translateY(-2px); 
  background-color: #f3e5f5 !important; 
}

.v-card { 
  border-radius: 16px !important; 
  border: 1px solid rgba(123, 31, 162, 0.3); 
}

.quick-action-card {
  flex: 1;
  min-width: 200px;
  max-width: 300px;
  cursor: pointer;
  transition: all 0.3s ease;
  border-radius: 16px !important;
}

.quick-action-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 25px rgba(123, 31, 162, 0.2) !important;
}

.update-item {
  background-color: rgba(123, 31, 162, 0.05);
  border: 1px solid rgba(123, 31, 162, 0.1);
  transition: all 0.2s ease;
}

.update-item:hover {
  background-color: rgba(123, 31, 162, 0.08);
}

.stat-box {
  flex: 1;
  min-width: 140px;
  background-color: #f3e5f5;
  border: 1px solid rgba(123, 31, 162, 0.2);
  transition: all 0.3s ease;
}

.stat-box:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(123, 31, 162, 0.15);
}
</style>