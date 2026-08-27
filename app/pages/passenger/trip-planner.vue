<script setup lang="ts">
// @ts-nocheck

definePageMeta({
  middleware: ['auth', 'passenger']
})

useHead({
  title: 'Trip Planner | PAMANA'
})

const { apiFetch } = useApi()
const toast = useToast()
const pageRoute = useRoute()
const router = useRouter()

const form = reactive({
  origin: 'San Luis, Pampanga',
  destination: 'City of San Fernando, Pampanga',
  departure: 'Depart now',
  vehicle: 'All vehicle types'
})

const departureOptions = [
  'Depart now',
  'Schedule for later'
]

const vehicleOptions = [
  'All vehicle types',
  'Jeepney only',
  'Van (UV Express)'
]

interface TripOptionStop {
  id: number
  documentId: string
  name: string
  sequence: number
  latitude: number | null
  longitude: number | null
  stop_type: string | null
}

interface TripOptionVehicle {
  id: number
  documentId: string
  vehicle_number: string
  plate_number: string | null
  vehicle_type: string
  vehicle_status: string
  occupancy_level: string | null
}

type TripOptionCategory = 'cheapest' | 'fastest' | 'most_reliable'

interface TripOption {
  id: string
  category: TripOptionCategory
  route_code: string
  route_name: string
  direction: 'outbound' | 'inbound'
  origin: string
  destination: string
  service_name: string
  vehicle: TripOptionVehicle | null
  pickup_stop: TripOptionStop | null
  dropoff_stop: TripOptionStop | null
  fare: number | null
  estimated_travel_minutes: number | null
  predicted_wait_minutes: { low: number; high: number } | null
  reliability_score: number
  confidence: number
  transfer_count: number
  total_journey_minutes: number
  stops: TripOptionStop[]
  is_recommended: boolean
  reason: string | null
  data_source: string
}

interface TripSearchResponse {
  origin: string
  destination: string
  options: TripOption[]
  recommended_option_id: string | null
}

const CATEGORY_META: Record<TripOptionCategory, { label: string; icon: string; badgeClass: string; ringClass: string }> = {
  cheapest: {
    label: 'Cheapest',
    icon: 'i-lucide-wallet',
    badgeClass: 'bg-emerald-100 text-emerald-700',
    ringClass: 'border-emerald-400/70 ring-2 ring-emerald-300/25'
  },
  fastest: {
    label: 'Fastest',
    icon: 'i-lucide-zap',
    badgeClass: 'bg-teal-100 text-teal-700',
    ringClass: 'border-teal-400/70 ring-2 ring-teal-300/25'
  },
  most_reliable: {
    label: 'Most Reliable',
    icon: 'i-lucide-shield-check',
    badgeClass: 'bg-sky-100 text-sky-700',
    ringClass: 'border-sky-400/70 ring-2 ring-sky-300/25'
  }
}

const VEHICLE_STATUS_LABELS: Record<string, string> = {
  available: 'Available',
  in_transit: 'In Transit',
  full: 'Full',
  offline: 'Offline'
}

const OCCUPANCY_LABELS: Record<string, string> = {
  empty: 'Empty',
  low: 'Low occupancy',
  moderate: 'Moderate occupancy',
  near_full: 'Near full',
  full: 'Full'
}

function vehicleStatusLabel(vehicle: TripOptionVehicle | null) {
  if (!vehicle) return 'Not specified'

  // occupancy can push a nominally "available" vehicle to effectively
  // "Near Full" from the passenger's point of view, so it takes priority
  // over the raw vehicle_status label.
  if (vehicle.occupancy_level === 'near_full') return 'Near Full'
  if (vehicle.occupancy_level === 'full' || vehicle.vehicle_status === 'full') return 'Full'

  return VEHICLE_STATUS_LABELS[vehicle.vehicle_status] || 'Unavailable'
}

function occupancyLabel(vehicle: TripOptionVehicle | null) {
  if (!vehicle?.occupancy_level) return null
  return OCCUPANCY_LABELS[vehicle.occupancy_level] || vehicle.occupancy_level
}

function reliabilityLabel(score: number) {
  if (score >= 70) return 'High'
  if (score >= 45) return 'Medium'
  return 'Low'
}

const options = ref<TripOption[]>([])
const recommendedOptionId = ref<string | null>(null)
const selectedOptionId = ref<string | null>(null)
const loading = ref(false)
const searched = ref(false)
const errorMessage = ref<string | null>(null)

const selectedOption = computed<TripOption | null>(() => {
  return options.value.find(option => option.id === selectedOptionId.value) ?? options.value[0] ?? null
})

const fareRange = computed(() => {
  const fares = options.value
    .map(option => option.fare)
    .filter((fare): fare is number => typeof fare === 'number' && Number.isFinite(fare))

  if (!fares.length) {
    return null
  }

  return {
    min: Math.min(...fares),
    max: Math.max(...fares)
  }
})

const selectedOptionStops = computed(() => {
  if (!Array.isArray(selectedOption.value?.stops)) {
    return []
  }

  return [...selectedOption.value.stops].sort((first, second) => (first.sequence ?? 0) - (second.sequence ?? 0))
})

// Map panel reacts to whichever card is selected, not just the recommended
// one: the polyline follows the selected option's own stop sequence, and
// pickup/drop-off get distinctly labeled markers. There is no live vehicle
// marker here - these demo vehicles are standby assignments, not on an
// active trip with a GPS ping, so plotting one would fabricate a position.
const selectedOptionMarkers = computed(() => {
  if (!selectedOption.value) return []

  const markers: Record<string, any>[] = []

  if (selectedOption.value.pickup_stop) {
    markers.push({ ...selectedOption.value.pickup_stop, label: `Pickup: ${selectedOption.value.pickup_stop.name}` })
  }

  if (selectedOption.value.dropoff_stop) {
    markers.push({ ...selectedOption.value.dropoff_stop, label: `Drop-off: ${selectedOption.value.dropoff_stop.name}` })
  }

  return markers
})

function getQueryValue(value: unknown) {
  if (Array.isArray(value)) {
    return typeof value[0] === 'string' ? value[0] : ''
  }

  return typeof value === 'string' ? value : ''
}

function loadLocationsFromQuery() {
  const origin = getQueryValue(pageRoute.query.from) || getQueryValue(pageRoute.query.origin)
  const destination = getQueryValue(pageRoute.query.to) || getQueryValue(pageRoute.query.destination)

  if (origin.trim()) {
    form.origin = origin.trim()
  }

  if (destination.trim()) {
    form.destination = destination.trim()
  }
}

function formatMoney(value: number | null | undefined) {
  if (typeof value !== 'number' || !Number.isFinite(value)) {
    return 'Fare unavailable'
  }

  return `₱${value.toFixed(2)}`
}

function optionMatchesVehiclePreference(option: TripOption) {
  if (form.vehicle === 'All vehicle types') {
    return true
  }

  const vehicleType = option.vehicle?.vehicle_type?.toLowerCase() || ''

  if (form.vehicle === 'Jeepney only') {
    return vehicleType.includes('jeep')
  }

  if (form.vehicle === 'Van (UV Express)') {
    return vehicleType.includes('van') || vehicleType.includes('uv')
  }

  return true
}

function validateSearch() {
  const origin = form.origin.trim()
  const destination = form.destination.trim()

  if (!origin || !destination) {
    toast.add({
      title: 'Location required',
      description: 'Enter both your starting point and destination.',
      color: 'error'
    })

    return false
  }

  if (origin.toLowerCase() === destination.toLowerCase()) {
    toast.add({
      title: 'Choose another destination',
      description: 'Your starting point and destination cannot be the same.',
      color: 'warning'
    })

    return false
  }

  return true
}

function swapLocations() {
  const currentOrigin = form.origin

  form.origin = form.destination
  form.destination = currentOrigin
}

async function updateSearchQuery() {
  await router.replace({
    query: {
      ...pageRoute.query,
      from: form.origin.trim(),
      to: form.destination.trim()
    }
  })
}

// Called directly by the search button - this performs the API call itself
// and does not depend on the Dashboard, a prior search result, or
// sessionStorage. onMounted below calls this the same way on a direct page
// load, so both navigation flows go through the exact same code path.
async function searchRoutes(updateQuery = true) {
  if (!validateSearch()) {
    return
  }

  loading.value = true
  errorMessage.value = null

  try {
    if (updateQuery) {
      await updateSearchQuery()
    }

    const response = await apiFetch<{ data: TripSearchResponse }>('/api/trip-search', {
      query: {
        origin: form.origin.trim(),
        destination: form.destination.trim()
      }
    })

    const receivedOptions = Array.isArray(response?.data?.options) ? response.data.options : []

    options.value = receivedOptions.filter(optionMatchesVehiclePreference)
    recommendedOptionId.value = response?.data?.recommended_option_id ?? null

    const recommended = options.value.find(option => option.id === recommendedOptionId.value)
    selectedOptionId.value = recommended?.id ?? options.value[0]?.id ?? null
  } catch (error: any) {
    options.value = []
    recommendedOptionId.value = null
    selectedOptionId.value = null

    errorMessage.value =
      error?.data?.error?.message ||
      error?.statusMessage ||
      'Unable to reach PAMANA right now. Please try again.'

    toast.add({
      title: 'Unable to search routes',
      description: errorMessage.value,
      color: 'error'
    })
  } finally {
    searched.value = true
    loading.value = false
  }
}

onMounted(() => {
  loadLocationsFromQuery()
  searchRoutes(false)
})
</script>

<template>
  <div>
    <PamanaPageHeader
      title="Trip Planner"
      role="passenger"
    />

    <div class="grid gap-5 lg:grid-cols-5">
      <!-- Search controls -->
      <div class="space-y-4 lg:col-span-2">
        <UCard
          class="glass rounded-30"
          :ui="{
            root: 'ring-0 rounded-30'
          }"
        >
          <div class="flex items-center justify-between">
            <h2
              class="font-display text-sm font-semibold text-neutral-900"
            >
              Where to?
            </h2>

            <UIcon
              name="i-lucide-navigation"
              class="size-4 text-lime-600"
            />
          </div>

          <form
            class="mt-4 space-y-3"
            @submit.prevent="searchRoutes(true)"
          >
            <!-- Origin -->
            <div
              class="flex items-center gap-2 rounded-2xl border border-neutral-900/10 bg-white/70 px-3 py-1.5 transition focus-within:border-lime-500 focus-within:ring-4 focus-within:ring-lime-300/15"
            >
              <UIcon
                name="i-lucide-circle"
                class="size-3 shrink-0 text-neutral-500"
              />

              <UInput
                v-model="form.origin"
                aria-label="Trip origin"
                placeholder="Enter your starting point"
                autocomplete="off"
                variant="none"
                class="planner-input w-full"
              />
            </div>

            <!-- Swap button -->
            <div class="flex items-center justify-center">
              <button
                type="button"
                class="flex size-9 items-center justify-center rounded-full border border-neutral-200 bg-white text-neutral-500 shadow-sm transition hover:border-lime-400 hover:bg-lime-50 hover:text-lime-700"
                aria-label="Swap origin and destination"
                @click="swapLocations"
              >
                <UIcon
                  name="i-lucide-arrow-down-up"
                  class="size-4"
                />
              </button>
            </div>

            <!-- Destination -->
            <div
              class="flex items-center gap-2 rounded-2xl border border-lime-400/40 bg-white/70 px-3 py-1.5 transition focus-within:border-lime-500 focus-within:ring-4 focus-within:ring-lime-300/15"
            >
              <UIcon
                name="i-lucide-map-pin"
                class="size-4 shrink-0 text-lime-600"
              />

              <UInput
                v-model="form.destination"
                aria-label="Trip destination"
                placeholder="Enter your destination"
                autocomplete="off"
                variant="none"
                class="planner-input w-full"
              />
            </div>

            <!-- Preferences -->
            <div class="grid grid-cols-1 gap-2 sm:grid-cols-2">
              <USelect
                v-model="form.departure"
                :items="departureOptions"
                aria-label="Departure preference"
                class="w-full"
              />

              <USelect
                v-model="form.vehicle"
                :items="vehicleOptions"
                aria-label="Vehicle preference"
                class="w-full"
              />
            </div>

            <UButton
              type="submit"
              block
              size="lg"
              icon="i-lucide-search"
              class="search-button rounded-full font-semibold"
              :loading="loading"
              :disabled="
                loading ||
                !form.origin.trim() ||
                !form.destination.trim()
              "
            >
              {{ loading ? 'Searching…' : 'Search Routes' }}
            </UButton>
          </form>
        </UCard>

        <!-- Fare estimate -->
        <UCard
          class="glass glow-lime rounded-30"
          :ui="{
            root: 'ring-0 rounded-30',
            body: 'relative z-10'
          }"
        >
          <div class="flex items-center justify-between gap-3">
            <div>
              <p
                class="font-display text-sm font-semibold text-neutral-900"
              >
                Fare estimate
              </p>

              <p
                v-if="fareRange"
                class="stat-num mt-2 text-3xl text-neutral-900"
              >
                ₱{{ fareRange.min.toFixed(0) }}

                <span
                  v-if="fareRange.max !== fareRange.min"
                >
                  –{{ fareRange.max.toFixed(0) }}
                </span>
              </p>

              <p
                v-else
                class="mt-2 text-sm font-medium text-neutral-500"
              >
                Search to calculate
              </p>
            </div>

            <span
              v-if="options.length"
              class="pill bg-lime-300/15 text-lime-700"
            >
              {{ options.length }} {{ options.length === 1 ? 'OPTION' : 'OPTIONS' }}
            </span>
          </div>

          <p class="mt-2 text-xs text-neutral-500">
            Three comparison choices - cheapest, fastest, and most reliable -
            each based on a real route, vehicle, and stop combination.
          </p>
        </UCard>
      </div>

      <!-- Trip option comparison cards -->
      <div class="space-y-3 lg:col-span-3">
        <div
          v-if="options.length"
          class="grid gap-3 sm:grid-cols-2 xl:grid-cols-3"
        >
          <button
            v-for="option in options"
            :key="option.id"
            type="button"
            class="glass card-lift flex h-full w-full flex-col rounded-30 p-4 text-left transition"
            :class="
              selectedOptionId === option.id
                ? CATEGORY_META[option.category].ringClass
                : ''
            "
            @click="selectedOptionId = option.id"
          >
            <div class="flex flex-wrap items-center gap-1.5">
              <span
                class="pill inline-flex items-center gap-1"
                :class="CATEGORY_META[option.category].badgeClass"
              >
                <UIcon :name="CATEGORY_META[option.category].icon" class="size-3" />
                {{ CATEGORY_META[option.category].label }}
              </span>

              <span
                v-if="option.is_recommended"
                class="pill bg-lime-100 text-lime-700"
              >
                Recommended
              </span>
            </div>

            <p class="mt-2.5 text-xs text-neutral-500">
              {{ option.origin }} → {{ option.destination }}
            </p>

            <p class="mt-0.5 text-sm font-semibold text-neutral-900">
              {{ option.service_name }}
            </p>

            <div class="mt-3 grid grid-cols-2 gap-x-3 gap-y-2 text-xs">
              <div>
                <p class="text-[10px] uppercase tracking-wide text-neutral-400">Fare</p>
                <p class="font-semibold text-lime-700">{{ formatMoney(option.fare) }}</p>
              </div>
              <div>
                <p class="text-[10px] uppercase tracking-wide text-neutral-400">Travel time</p>
                <p class="font-semibold text-neutral-900">{{ option.estimated_travel_minutes ?? '—' }} min</p>
              </div>
              <div>
                <p class="text-[10px] uppercase tracking-wide text-neutral-400">Predicted wait</p>
                <p class="font-semibold text-neutral-900">
                  <template v-if="option.predicted_wait_minutes">
                    {{ option.predicted_wait_minutes.low }}–{{ option.predicted_wait_minutes.high }} min
                  </template>
                  <template v-else>—</template>
                </p>
              </div>
              <div>
                <p class="text-[10px] uppercase tracking-wide text-neutral-400">Reliability</p>
                <p class="font-semibold text-neutral-900">{{ reliabilityLabel(option.reliability_score) }}</p>
              </div>
            </div>

            <div class="mt-3 space-y-1 rounded-2xl bg-neutral-900/[0.035] p-3 text-xs">
              <div class="flex items-center justify-between gap-2">
                <span class="text-neutral-500">Vehicle</span>
                <span class="font-semibold text-neutral-900">{{ option.vehicle?.vehicle_number || 'Not yet assigned' }}</span>
              </div>
              <div v-if="option.vehicle?.plate_number" class="flex items-center justify-between gap-2">
                <span class="text-neutral-500">Plate</span>
                <span class="font-medium text-neutral-700">{{ option.vehicle.plate_number }}</span>
              </div>
              <div class="flex items-center justify-between gap-2">
                <span class="text-neutral-500">Status</span>
                <span class="font-medium text-neutral-700">{{ vehicleStatusLabel(option.vehicle) }}</span>
              </div>
              <div v-if="occupancyLabel(option.vehicle)" class="flex items-center justify-between gap-2">
                <span class="text-neutral-500">Occupancy</span>
                <span class="font-medium text-neutral-700">{{ occupancyLabel(option.vehicle) }}</span>
              </div>
              <div class="flex items-center justify-between gap-2">
                <span class="text-neutral-500">Pickup</span>
                <span class="truncate font-medium text-neutral-700">{{ option.pickup_stop?.name || '—' }}</span>
              </div>
              <div class="flex items-center justify-between gap-2">
                <span class="text-neutral-500">Drop-off</span>
                <span class="truncate font-medium text-neutral-700">{{ option.dropoff_stop?.name || '—' }}</span>
              </div>
              <div v-if="option.transfer_count > 0" class="flex items-center gap-1.5 pt-1 text-amber-700">
                <UIcon name="i-lucide-repeat" class="size-3.5 shrink-0" />
                <span>Includes {{ option.transfer_count }} transfer{{ option.transfer_count > 1 ? 's' : '' }}</span>
              </div>
            </div>

            <p
              v-if="option.reason"
              class="mt-2.5 text-xs leading-relaxed text-neutral-500"
            >
              {{ option.reason }}
            </p>

            <p class="mt-2 text-[10px] uppercase tracking-wide text-neutral-300">
              {{ option.data_source === 'observed' ? 'Based on recent trip activity' : 'Simulated pilot data' }}
            </p>
          </button>
        </div>

        <!-- API error -->
        <UAlert
          v-if="errorMessage"
          color="error"
          variant="soft"
          icon="i-lucide-wifi-off"
          title="Unable to search routes"
          :description="errorMessage"
          class="rounded-2xl"
        />

        <!-- No results / ready state -->
        <UCard
          v-if="!loading && !options.length && !errorMessage"
          class="glass rounded-30"
          :ui="{ root: 'ring-0 rounded-30' }"
        >
          <div
            class="flex flex-col items-center py-7 text-center"
          >
            <span
              class="flex size-12 items-center justify-center rounded-2xl bg-lime-300/15"
            >
              <UIcon
                :name="
                  searched
                    ? 'i-lucide-route-off'
                    : 'i-lucide-route'
                "
                class="size-6 text-lime-600"
              />
            </span>

            <h2
              class="mt-3 font-display font-semibold text-neutral-900"
            >
              {{
                searched
                  ? 'No matching active routes'
                  : 'Ready to plan your trip'
              }}
            </h2>

            <p
              class="mt-1 max-w-sm text-sm text-neutral-500"
            >
              Try a different origin, destination, or vehicle
              preference.
            </p>
          </div>
        </UCard>

        <!-- Stops -->
        <UAlert
          v-if="selectedOptionStops.length"
          color="warning"
          variant="soft"
          icon="i-lucide-info"
          :title="selectedOption ? `${CATEGORY_META[selectedOption.category].label} route stop details` : 'Route stop details'"
          :description="
            selectedOptionStops
              .map(stop => stop.name)
              .join(' → ')
          "
          class="rounded-2xl"
        />

        <!-- Map -->
        <PamanaMapPanel
          icon="i-lucide-map"
          :label="
            selectedOption
              ? `${selectedOption.route_code} · ${CATEGORY_META[selectedOption.category].label} route preview`
              : 'Route preview map'
          "
          height="224px"
          tone="lime"
          :route-points="selectedOptionStops"
          :markers="selectedOptionMarkers"
        />

        <p class="text-xs text-neutral-500">
          Select any card to update the stop details and map below. Route
          options are live from PAMANA's trip-search API.
        </p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.planner-input :deep(input) {
  color: #171717 !important;
  caret-color: #65a30d !important;
}

.planner-input :deep(input::placeholder) {
  color: #737373 !important;
  opacity: 1 !important;
}

.search-button {
  background-color: #84cc16 !important;
  color: #171717 !important;
}

.search-button:hover {
  background-color: #65a30d !important;
  color: #ffffff !important;
}

.search-button:disabled {
  cursor: not-allowed;
  opacity: 0.65;
}
</style>
