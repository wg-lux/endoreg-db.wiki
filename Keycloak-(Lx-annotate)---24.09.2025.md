## Functionalities

* Django + Keycloak handle login and roles (server side).
* DRF + policy.py decide which API URLs are allowed for which roles, includes optional RBAC.
* A small “bootstrap” JSON from the back-end tells the front-end what the user can do (capabilities).
* Vue + Pinia + router + v-can directive use those capabilities to:
   * Show/hide pages and buttons.
   * Redirect unauthorized users away from restricted routes.
* Axios interceptors make sure unauthenticated users get sent to the Keycloak login page automatically (no separate SPA login).

## Example
1. How ```/patienten``` is protected today (end-to-end).
2. How to protect a patient detail page (e.g. ```/patienten/123```) that uses "patient-detail": "data:read" on the backed.
3. What actually happens if an unauthorized user tries anyway.

```python
# libs/endoreg-db/endoreg_db/views/patient/patient.py
class PatientViewSet(viewsets.ModelViewSet):
    queryset = Patient.objects.all()
    serializer_class = PatientSerializer
    permission_classes = [IsAuthenticated, PolicyPermission]
```
```python
* IsAuthenticated : tells about user must be logged in.
* PolicyPermission : it checks route to role mapping in policy.py.
```
```python 
// Global route guard : frontend/src/router/index.ts
router.beforeEach((to, _from, next) => {
  const cap = (to.meta as any)?.cap as string | undefined
  if (!cap) return next()  // route without cap → always allowed

  const auth = useAuthKcStore()
  if (!auth.loaded) return next()  // bootstrap not loaded, let AuthCheck handle UI

  if (auth.can(cap, 'GET')) return next()
  return next({ path: '/', query: { denied: '1' } })  // bounce back
})

# The guard uses the Pinia store:
// frontend/src/stores/auth_kc.ts
export const useAuthKcStore = defineStore('auth_kc', {
  // ...
  actions: {
    can(key: string, method: 'GET'|'POST'|'PUT'|'PATCH'|'DELETE'|'HEAD'|'OPTIONS' = 'GET') {
      const composite = `${key}:${method.toUpperCase()}`
      if (this.caps.hasOwnProperty(composite)) return !!this.caps[composite]
      if (this.caps.hasOwnProperty(key)) return !!this.caps[key]
      return false
    },
  },
})
```
**whereas,Route config:**
```python
{
  path: '/patienten',
  name: 'Patienten',
  component: () => import('@/views/PatientOverview.vue'),
  meta: {
    description: 'Hier können Sie alle Patienten einsehen und verwalten.',
    cap: 'page.patients.view'  // <-- capability key for UI //capabilities derived from roles/policy.
  }
}
// and for
{
  path: '/patienten/:id(\\d+)',
  name: 'PatientenDetail',
  component: () => import('@/views/PatientDetail.vue'),
  props: (route) => ({ id: Number(route.params.id) }),
  meta: {
    description: 'Details eines Patienten.',
    cap: 'page.patients.view'  // or more specific, e.g. 'page.patients.detail'
  }
}

```
* Only users with capability ```page.patients.view``` (usually mapped from role ```data:read``` or ```data:write```) can open ```/patienten```.
* Others are redirected to ```/``` with ```?denied=1```.
* So ```/patienten``` is protected on two levels:
  * Backend (/api/patients) : must have correct Keycloak role.
  * Frontend (route guarding) : must have capability in auth_kc store.

# Protected Patient Detail Route (Frontend)

This documents how to add a protected patient detail view, hide the UI for unauthorized users, and fetch the patient from the API. Paste the snippets into the indicated files.

## Backend policy (example)
```
"patient-detail": "data:read"  →  GET /api/patients/:id/
```
The backend must include capability keys (e.g. `page.patients.view` or `page.patients.detail`) in the user's capability payload and return 403 for unauthorized requests.

---

## Step 1 — Add protected route for detail

Add this route to your router so the existing route-guard enforces capability checks:

````typescript
// filepath: frontend/src/router/index.ts
{
  path: '/patienten/:id(\\d+)',
  name: 'PatientenDetail',
  component: () => import('@/views/PatientDetail.vue'),
  props: (route) => ({ id: Number(route.params.id) }),
  meta: {
    description: 'Details eines Patienten.',
    cap: 'page.patients.view' // or 'page.patients.detail'
  }
}
```
Notes:

Route guard should call something like auth.can('page.patients.view', 'GET').

Step 2 — Hide the "Details" button for unauthorized users
In your patient list, use the permission directive to hide the button:
```
<!-- filepath: frontend/src/views/PatientOverview.vue -->
<tr v-for="p in patients" :key="p.id">
  <td>{{ p.first_name }} {{ p.last_name }}</td>
  <td>
    <button
      v-can="'page.patients.view:GET'"
      @click="$router.push({ path: `/patienten/${p.id}` })"
    >
      Details
    </button>
  </td>
</tr>
```
Directive behaviour example:
```typescript
// filepath: frontend/src/directives/can_kc.ts
// Pseudo: hide element if not allowed
if (!allowed) el.style.display = 'none'
```
Notes:
Hiding the button is UX only. Backend must still enforce permissions.

Step 3 _ API call in the detail view
Fetch patient data and handle 403 in the detail component:
```typescript
// filepath: frontend/src/views/PatientDetail.vue
<script setup lang="ts">
import { onMounted, ref } from 'vue'
import axios from 'axios'
const props = defineProps<{ id: number }>()

const patient = ref<any>(null)
const error   = ref<string | null>(null)

onMounted(async () => {
  try {
    const res = await axios.get(`/api/patients/${props.id}/`)
    patient.value = res.data
  } catch (e: any) {
    if (e?.response?.status === 403) {
      error.value = 'Sie haben keine Berechtigung, diesen Patienten zu sehen.'
    } else {
      error.value = 'Fehler beim Laden der Patientendaten.'
    }
  }
})
</script>

<template>
  <div>
    <div v-if="error">{{ error }}</div>
    <div v-else-if="patient">
      <h2>{{ patient.first_name }} {{ patient.last_name }}</h2>
      <!-- other fields -->
    </div>
    <div v-else>Loading…</div>
  </div>
</template>

```
Summary / Where to paste
Router snippet → frontend/src/router/index.ts
Patient overview button → frontend/src/views/PatientOverview.vue
Detail view → frontend/src/views/PatientDetail.vue
Permission directive → frontend/src/directives/can_kc.ts
Keep the backend capability keys consistent with the meta.cap used in routes and the v-can checks. Frontend checks are UX-level; backend must enforce and return 403 for unauthorized access.