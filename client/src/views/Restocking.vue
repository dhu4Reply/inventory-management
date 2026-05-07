<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Recommend items to restock based on demand growth</p>
    </div>

    <div v-if="submitted" class="success-banner">
      Restocking order placed! Check the
      <router-link to="/orders">Orders tab</router-link>
      to track it.
    </div>

    <div v-if="loading" class="loading">Loading restocking recommendations...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Available Budget</h3>
          <span class="budget-value">${{ budget.toLocaleString() }}</span>
        </div>

        <div class="slider-container">
          <input
            type="range"
            :min="10000"
            :max="500000"
            :step="10000"
            v-model.number="budget"
            class="budget-slider"
          />
          <div class="slider-labels">
            <span>$10,000</span>
            <span>$500,000</span>
          </div>
        </div>

        <div class="budget-bar-container">
          <div class="budget-bar">
            <div
              class="budget-bar-fill"
              :class="{
                'budget-bar-over': budgetUsedPct >= 100,
                'budget-bar-warning': budgetUsedPct >= 90 && budgetUsedPct < 100
              }"
              :style="{ width: budgetUsedPct + '%' }"
            ></div>
          </div>
        </div>

        <div class="budget-summary">
          <span>${{ totalCost.toLocaleString() }} used of ${{ budget.toLocaleString() }} budget</span>
          <span :class="remainingBudget < 0 ? 'budget-negative' : 'budget-remaining'">
            ${{ Math.abs(remainingBudget).toLocaleString() }} {{ remainingBudget < 0 ? 'over budget' : 'remaining' }}
          </span>
        </div>
      </div>

      <!-- Recommendations Table Card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items ({{ selectedSkus.size }} selected)</h3>
        </div>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th class="col-check"></th>
                <th>SKU</th>
                <th>Item</th>
                <th>Growth</th>
                <th>Recommended Qty</th>
                <th>Unit Cost</th>
                <th>Subtotal</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in allItems"
                :key="item.item_sku"
                :class="{ 'row-selected': selectedSkus.has(item.item_sku) }"
                @click="toggleItem(item.item_sku)"
                class="clickable-row"
              >
                <td class="col-check">
                  <input
                    type="checkbox"
                    :checked="selectedSkus.has(item.item_sku)"
                    @click.stop="toggleItem(item.item_sku)"
                  />
                </td>
                <td class="sku-cell">{{ item.item_sku }}</td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span class="badge increasing">+{{ item.growth_pct.toFixed(1) }}%</span>
                </td>
                <td>{{ item.recommended_qty.toLocaleString() }}</td>
                <td>${{ item.unit_cost.toLocaleString() }}</td>
                <td><strong>${{ (item.unit_cost * item.recommended_qty).toLocaleString() }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Footer bar -->
        <div class="table-footer">
          <span class="footer-summary">
            {{ selectedSkus.size }} item{{ selectedSkus.size !== 1 ? 's' : '' }} selected
            &middot; Total: ${{ totalCost.toLocaleString() }}
          </span>
          <button
            class="btn-primary"
            :disabled="selectedSkus.size === 0 || submitting"
            @click="placeOrder"
          >
            {{ submitting ? 'Placing Order...' : 'Place Order' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(100000)
    const allItems = ref([])
    const selectedSkus = ref(new Set())
    const loading = ref(true)
    const submitting = ref(false)
    const submitted = ref(false)
    const error = ref(null)

    const totalCost = computed(() =>
      allItems.value
        .filter(i => selectedSkus.value.has(i.item_sku))
        .reduce((sum, i) => sum + i.unit_cost * i.recommended_qty, 0)
    )

    const remainingBudget = computed(() => budget.value - totalCost.value)

    const budgetUsedPct = computed(() =>
      Math.min(100, (totalCost.value / budget.value) * 100)
    )

    const applyGreedySelection = () => {
      const picked = new Set()
      let remaining = budget.value
      for (const item of allItems.value) {
        const cost = item.unit_cost * item.recommended_qty
        if (cost <= remaining) {
          picked.add(item.item_sku)
          remaining -= cost
        }
      }
      selectedSkus.value = picked
    }

    watch(budget, applyGreedySelection)

    const toggleItem = (sku) => {
      const s = new Set(selectedSkus.value)
      if (s.has(sku)) s.delete(sku)
      else s.add(sku)
      selectedSkus.value = s
    }

    const placeOrder = async () => {
      submitting.value = true
      try {
        const items = allItems.value
          .filter(i => selectedSkus.value.has(i.item_sku))
          .map(i => ({
            sku: i.item_sku,
            name: i.item_name,
            quantity: i.recommended_qty,
            unit_cost: i.unit_cost
          }))
        await api.createRestockingOrder({ items, total_value: totalCost.value })
        submitted.value = true
      } catch (err) {
        error.value = 'Failed to place order: ' + err.message
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    const loadItems = async () => {
      loading.value = true
      error.value = null
      try {
        allItems.value = await api.getRestockingItems()
        applyGreedySelection()
      } catch (err) {
        error.value = 'Failed to load restocking items'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    onMounted(loadItems)

    return {
      budget,
      allItems,
      selectedSkus,
      loading,
      submitting,
      submitted,
      error,
      totalCost,
      remainingBudget,
      budgetUsedPct,
      toggleItem,
      placeOrder
    }
  }
}
</script>

<style scoped>
.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 1rem 1.25rem;
  border-radius: 8px;
  margin-bottom: 1.25rem;
  font-weight: 500;
  font-size: 0.938rem;
}

.success-banner a {
  color: #065f46;
  font-weight: 700;
  text-decoration: underline;
}

.budget-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.slider-container {
  margin-bottom: 1rem;
}

.budget-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  box-shadow: 0 1px 3px rgba(37, 99, 235, 0.4);
  transition: background 0.15s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  background: #1d4ed8;
}

.budget-slider::-moz-range-thumb {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: none;
  box-shadow: 0 1px 3px rgba(37, 99, 235, 0.4);
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  margin-top: 0.375rem;
  font-size: 0.75rem;
  color: #64748b;
}

.budget-bar-container {
  margin-bottom: 0.75rem;
}

.budget-bar {
  width: 100%;
  height: 6px;
  background: #e2e8f0;
  border-radius: 3px;
  overflow: hidden;
}

.budget-bar-fill {
  height: 100%;
  background: #2563eb;
  border-radius: 3px;
  transition: width 0.3s ease, background 0.3s ease;
}

.budget-bar-fill.budget-bar-warning {
  background: #ea580c;
}

.budget-bar-fill.budget-bar-over {
  background: #dc2626;
}

.budget-summary {
  display: flex;
  justify-content: space-between;
  font-size: 0.875rem;
  color: #64748b;
}

.budget-remaining {
  color: #059669;
  font-weight: 600;
}

.budget-negative {
  color: #dc2626;
  font-weight: 600;
}

.col-check {
  width: 40px;
}

.sku-cell {
  font-family: monospace;
  font-size: 0.813rem;
  color: #475569;
}

.row-selected {
  background-color: #eff6ff !important;
}

.clickable-row {
  cursor: pointer;
}

.table-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 0.75rem 0.25rem;
  border-top: 1px solid #e2e8f0;
  margin-top: 0.75rem;
}

.footer-summary {
  font-size: 0.938rem;
  color: #475569;
  font-weight: 500;
}

.btn-primary {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.625rem 1.5rem;
  border-radius: 6px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s ease;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}
</style>
