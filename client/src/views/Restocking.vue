<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Greedy budget allocation across high-demand items</p>
    </div>

    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Budget</h3>
      </div>
      <div class="budget-slider-section">
        <input type="range" min="0" max="50000" step="500" v-model.number="budget" />
        <div class="budget-display">${{ budget.toLocaleString() }}</div>
      </div>
    </div>

    <div v-if="loading" class="loading">Loading demand forecasts...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <div class="stats-grid">
        <div class="stat-card info">
          <div class="stat-label">Items Recommended</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
        <div class="stat-card warning">
          <div class="stat-label">Total Cost</div>
          <div class="stat-value">${{ totalCost.toLocaleString() }}</div>
        </div>
        <div class="stat-card" :class="remainingBudget >= 0 ? 'success' : 'danger'">
          <div class="stat-label">Remaining Budget</div>
          <div class="stat-value">${{ remainingBudget.toLocaleString() }}</div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items</h3>
        </div>
        <div class="table-container" v-if="recommendations.length > 0">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item</th>
                <th>Trend</th>
                <th>Demand Gap</th>
                <th>Unit Cost</th>
                <th>Total Cost</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.item_sku">
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td>{{ item.gap }}</td>
                <td>${{ item.unit_cost.toLocaleString() }}</td>
                <td>${{ item.lineCost.toLocaleString() }}</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div v-if="recommendations.length === 0" class="empty-state">
          Increase your budget to see recommendations.
        </div>
      </div>

      <div class="card" v-if="!placedOrder">
        <button
          class="place-order-btn"
          :disabled="recommendations.length === 0 || placing"
          @click="placeOrder"
        >
          {{ placing ? 'Placing Order...' : 'Place Order' }}
        </button>
        <div v-if="placeError" class="error">{{ placeError }}</div>
      </div>

      <div class="card success-card" v-else>
        Order {{ placedOrder.order_number }} placed. Expected delivery in 14 days.
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const loading = ref(true)
    const error = ref(null)
    const allForecasts = ref([])
    const budget = ref(10000)
    const placing = ref(false)
    const placeError = ref(null)
    const placedOrder = ref(null)

    const recommendations = computed(() => {
      let remaining = budget.value
      const candidates = allForecasts.value
        .map(f => ({
          ...f,
          gap: f.forecasted_demand - f.current_demand,
          lineCost: (f.forecasted_demand - f.current_demand) * (f.unit_cost ?? 0)
        }))
        .filter(f => f.gap > 0 && f.unit_cost > 0)
        .sort((a, b) => b.gap - a.gap)

      return candidates.reduce((acc, item) => {
        if (item.lineCost <= remaining) {
          acc.push(item)
          remaining -= item.lineCost
        }
        return acc
      }, [])
    })

    const totalCost = computed(() =>
      recommendations.value.reduce((sum, i) => sum + i.lineCost, 0)
    )

    const remainingBudget = computed(() => budget.value - totalCost.value)

    const loadForecasts = async () => {
      loading.value = true
      error.value = null
      try {
        allForecasts.value = await api.getDemandForecasts()
      } catch (err) {
        error.value = 'Failed to load demand forecasts: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      placing.value = true
      placeError.value = null
      try {
        const order = await api.createOrder({
          order_number: `RST-${Date.now()}`,
          customer: 'Internal Restocking',
          items: recommendations.value.map(i => ({
            sku: i.item_sku,
            name: i.item_name,
            quantity: i.gap,
            unit_price: i.unit_cost
          })),
          status: 'Processing',
          order_date: new Date().toISOString(),
          expected_delivery: new Date(Date.now() + 14 * 24 * 60 * 60 * 1000).toISOString(),
          total_value: totalCost.value,
          source: 'restocking'
        })
        placedOrder.value = order
      } catch (err) {
        placeError.value = 'Failed to place order: ' + err.message
        console.error(err)
      } finally {
        placing.value = false
      }
    }

    onMounted(loadForecasts)

    return {
      loading,
      error,
      budget,
      recommendations,
      totalCost,
      remainingBudget,
      placing,
      placeError,
      placedOrder,
      placeOrder
    }
  }
}
</script>

<style scoped>
.budget-slider-section {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  padding: 1rem 0;
}

input[type="range"] {
  flex: 1;
  accent-color: #2563eb;
  cursor: pointer;
}

.budget-display {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
  min-width: 120px;
}

.empty-state {
  text-align: center;
  padding: 2rem;
  color: #64748b;
}

.place-order-btn {
  display: inline-block;
  padding: 0.625rem 1.5rem;
  background: #2563eb;
  color: white;
  font-size: 0.938rem;
  font-weight: 600;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.2s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.success-card {
  border-left: 4px solid #059669;
  background: #f0fdf4;
  color: #065f46;
  font-weight: 500;
}
</style>
