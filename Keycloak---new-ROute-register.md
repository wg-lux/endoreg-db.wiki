We have RBAC and global authentication (route-specific) too.
In a new ViewSet add
```python
# import
from rest_framework.permissions import IsAuthenticated
from endoreg_db.authz.permissions import PolicyPermission

# add in class
permission_classes = [IsAuthenticated, PolicyPermission] 
# e.g 
class ReportViewSet(ReadOnlyModelViewSet):
    queryset = Report.objects.all()
    serializer_class = ReportSerializer
    permission_classes = [IsAuthenticated, PolicyPermission]
```
If RBAC, then use the routers
```python
# libs/endoreg-db/endoreg_db/urls/__init__.py
# just example
router.register(r'reports', ReportViewSet, basename='report')
# this creates
## report-list : GET /api/reports/
## report-detail : GET /api/reports/{id}/
```
Backend: define RBAC policy (single source of truth)
```python
# libs/endoreg-db/endoreg_db/authz/policy.py

REQUIRED_ROLES = {
    # existing ones ...
    "report-list": "report:read",
    "report-detail": "report:read",
}
# (or whatever role naming used)
```
Backend: expose frontend capability, add capabilities 
```python
# libs/endoreg-db/endoreg_db/authz/views_auth.py
PAGE_CAPS = {
    "page.patients.view": ("patient-list", "GET"),
    "page.reports.view": ("report-list", "GET"),   # ← ADD THIS
}
```
Frontend: add the route (LX Annotate)

```ts
// frontend/src/router/index.ts
{
  path: '/reports',
  name: 'Reports',
  component: () => import('@/views/ReportOverview.vue'),
  meta: {
    description: 'Reports overview',
    cap: 'page.reports.view',
    // hardProtect: true   // ← ONLY if you want hard block, Add hardProtect: true ONLY if page must never open for unauthorized users
  }
}

```
Frontend: add in the implemented page, for example
```ts
// frontend/src/views/ReportOverview.vue
import { useAuthKcStore } from '@/stores/auth_kc'
const auth = useAuthKcStore()
const canView = computed(() =>
  auth.can('page.reports.view', 'GET')

// just example
<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import axios from 'axios'
import { useAuthKcStore } from '@/stores/auth_kc'

const auth = useAuthKcStore()
const reports = ref([])
const error = ref<string | null>(null)

const canView = computed(() =>
  auth.can('page.reports.view', 'GET')
)

onMounted(async () => {
  if (!canView.value) {
    error.value = 'Keine Berechtigung'
    return
  }

  try {
    const res = await axios.get('/api/reports/')
    reports.value = res.data
  } catch (e) {
    error.value = 'Fehler beim Laden'
  }
})
</script>

)

```

Useful Paths:-
Authentication:
```python
lx_annotate/settings_base.py
lx_annotate/settings_dev.py
config/settings/keycloak.py

```
OIDC routes:
```python
/oidc/authenticate/
/oidc/callback/
/oidc/logout/
```

Root URLs:
```python
endoreg_db/urls/root_urls.py
```
Auth views:
```python
endoreg_db/authz/views_auth.py
```
RBAC enforcement:
```
endoreg_db/authz/permissions.py
endoreg_db/authz/policy.py

```
Authentication handling in Lx-annotate:
```python
frontend/src/lib/http_kc.ts
frontend/src/utils/http_kc.ts

```
Auth state store:
```python
frontend/src/stores/auth_kc.ts
```
Auth UI gate:
```python
frontend/src/components/AuthCheck.vue
```
Login UI (fallback):
```python
frontend/src/components/LoginComponent.vue

```
Router (auth + RBAC UX):
```python
frontend/src/router/index.ts
```
Capabilities usage:
```python
frontend/src/directives/can_kc.ts

```
