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
```
* Only users with capability ```page.patients.view``` (usually mapped from role ```data:read``` or ```data:write```) can open ```/patienten```.
* Others are redirected to ```/``` with ```?denied=1```.
* So ```/patienten``` is protected on two levels:
  * Backend (/api/patients) : must have correct Keycloak role.
  * Frontend (route guarding) : must have capability in auth_kc store.