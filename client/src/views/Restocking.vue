<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>

      <!-- Budget Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budgetTitle') }}</h3>
        </div>
        <p class="card-help">{{ t('restocking.budgetHelp') }}</p>
        <div class="budget-display">
          {{ currencySymbol }}{{ budget.toLocaleString() }}
        </div>
        <input
          type="range"
          v-model.number="budget"
          :min="0"
          :max="maxBudget"
          :step="500"
          class="budget-slider"
        />
        <div class="budget-range-labels">
          <span>{{ currencySymbol }}0</span>
          <span>{{ currencySymbol }}{{ maxBudget.toLocaleString() }}</span>
        </div>
      </div>

      <!-- Summary Stats -->
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-label">{{ t('restocking.budget') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</div>
        </div>
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.totalCost') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ totalCost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</div>
        </div>
        <div :class="['stat-card', remaining >= 0 ? 'success' : 'danger']">
          <div class="stat-label">{{ t('restocking.remaining') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ remaining.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">{{ t('restocking.itemsSelected') }}</div>
          <div class="stat-value">{{ recommendations.length }}</div>
        </div>
      </div>

      <!-- Success / Error message -->
      <div v-if="successMessage" class="success-banner">{{ successMessage }}</div>
      <div v-if="submitError" class="error">{{ submitError }}</div>

      <!-- Recommendations Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendationsTitle') }}</h3>
          <button
            class="btn-primary"
            :disabled="submitting || recommendations.length === 0"
            @click="placeOrder"
          >
            {{ submitting ? t('restocking.placing') : t('restocking.placeOrder') }}
          </button>
        </div>
        <p class="card-help">{{ t('restocking.recommendationsHelp') }}</p>

        <div v-if="recommendations.length === 0" class="no-items">
          {{ t('restocking.noItems') }}
        </div>
        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>{{ t('restocking.table.sku') }}</th>
                <th>{{ t('restocking.table.itemName') }}</th>
                <th>{{ t('restocking.table.category') }}</th>
                <th>{{ t('restocking.table.onHand') }}</th>
                <th>{{ t('restocking.table.forecast') }}</th>
                <th>{{ t('restocking.table.shortfall') }}</th>
                <th>{{ t('restocking.table.orderQty') }}</th>
                <th>{{ t('restocking.table.unitCost') }}</th>
                <th>{{ t('restocking.table.lineCost') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.item_sku">
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ translateProductName(item.item_name) }}</td>
                <td>{{ item.category }}</td>
                <td>{{ item.quantity_on_hand.toLocaleString() }}</td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td>{{ item.shortfall.toLocaleString() }}</td>
                <td><strong>{{ item.quantity.toLocaleString() }}</strong></td>
                <td>{{ currencySymbol }}{{ item.unit_cost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</td>
                <td><strong>{{ currencySymbol }}{{ item.lineCost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency, translateProductName } = useI18n()

    const currencySymbol = computed(() => {
      return currentCurrency.value === 'JPY' ? '¥' : '$'
    })

    const loading = ref(true)
    const error = ref(null)
    const forecasts = ref([])

    const budget = ref(0)
    const submitting = ref(false)
    const successMessage = ref(null)
    const submitError = ref(null)

    // Compute the maximum budget needed (sum of all positive-shortfall line costs),
    // rounded up to the nearest 500 so the slider max covers every candidate.
    const maxBudget = computed(() => {
      const total = forecasts.value.reduce((sum, item) => {
        const shortfall = item.forecasted_demand - item.quantity_on_hand
        if (shortfall > 0) {
          return sum + shortfall * item.unit_cost
        }
        return sum
      }, 0)
      // Ceiling to nearest 500
      return Math.ceil(total / 500) * 500
    })

    // Greedy recommendation algorithm:
    // 1. Compute shortfall per item; discard items with shortfall <= 0.
    // 2. Sort by shortfall descending (largest stock gap = highest urgency first).
    // 3. Iterate the sorted list and greedily include each item if its line cost
    //    fits within the remaining budget. We do NOT break on the first item that
    //    overflows — a cheaper item further down the list may still fit.
    const recommendations = computed(() => {
      // Build candidates with pre-computed shortfall and lineCost
      const candidates = forecasts.value
        .map(item => {
          const shortfall = item.forecasted_demand - item.quantity_on_hand
          const lineCost = shortfall * item.unit_cost
          return {
            item_sku: item.item_sku,
            item_name: item.item_name,
            category: item.category,
            quantity_on_hand: item.quantity_on_hand,
            forecasted_demand: item.forecasted_demand,
            shortfall,
            quantity: shortfall,      // order quantity equals the shortfall
            unit_cost: item.unit_cost,
            lineCost
          }
        })
        .filter(item => item.shortfall > 0)

      // Sort by shortfall descending (biggest gap first = highest urgency)
      candidates.sort((a, b) => b.shortfall - a.shortfall)

      // Greedy selection: keep adding items as long as cumulative cost <= budget.
      // Skipping an item that doesn't fit does NOT stop the loop; a cheaper item
      // later in the list can still fit within the remaining budget.
      let remaining = budget.value
      const selected = []
      for (const item of candidates) {
        if (item.lineCost <= remaining) {
          selected.push(item)
          remaining -= item.lineCost
        }
      }
      return selected
    })

    const totalCost = computed(() => {
      return recommendations.value.reduce((sum, item) => sum + item.lineCost, 0)
    })

    const remaining = computed(() => budget.value - totalCost.value)

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        forecasts.value = await api.getDemandForecasts()

        // Initialize budget to ~50% of maxBudget (after data is loaded),
        // rounded to the nearest 500, so the demo opens with a partial selection.
        // Guard against maxBudget === 0 to avoid a division-by-zero edge case.
        if (maxBudget.value > 0) {
          budget.value = Math.round((maxBudget.value * 0.5) / 500) * 500
        } else {
          budget.value = 0
        }
      } catch (err) {
        error.value = 'Failed to load demand forecasts: ' + err.message
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      submitting.value = true
      successMessage.value = null
      submitError.value = null
      try {
        const items = recommendations.value.map(item => ({
          sku: item.item_sku,
          name: item.item_name,
          quantity: item.quantity,
          unit_price: item.unit_cost
        }))
        const created = await api.createRestockingOrder({
          items,
          budget: budget.value
        })
        successMessage.value = t('restocking.orderPlaced', { orderNumber: created.order_number })
      } catch (err) {
        submitError.value = t('restocking.orderFailed', { error: err.message })
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadData)

    return {
      t,
      currencySymbol,
      translateProductName,
      loading,
      error,
      budget,
      maxBudget,
      recommendations,
      totalCost,
      remaining,
      submitting,
      successMessage,
      submitError,
      placeOrder
    }
  }
}
</script>

<style scoped>
.card-help {
  color: #64748b;
  font-size: 0.875rem;
  margin-bottom: 1rem;
}

.budget-display {
  font-size: 2.5rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
  margin-bottom: 1rem;
}

.budget-slider {
  width: 100%;
  height: 6px;
  accent-color: var(--color-accent);
  cursor: pointer;
  display: block;
  margin-bottom: 0.5rem;
}

.budget-range-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.813rem;
  color: #64748b;
}

.no-items {
  text-align: center;
  padding: 2.5rem 1rem;
  color: #64748b;
  font-size: 0.938rem;
}

.btn-primary {
  background: var(--color-accent);
  color: white;
  border: none;
  padding: 0.625rem 1.25rem;
  border-radius: 8px;
  font-weight: 500;
  font-size: 0.875rem;
  cursor: pointer;
  transition: background 0.2s ease;
  white-space: nowrap;
}

.btn-primary:hover:not(:disabled) {
  background: var(--color-accent-hover);
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.success-banner {
  background: #d1fae5;
  color: #065f46;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  font-size: 0.938rem;
  border: 1px solid #a7f3d0;
}
</style>
