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
# just example
router.register(r'reports', ReportViewSet, basename='report')
# this creates
## report-list : GET /api/reports/
## report-detail : GET /api/reports/{id}/
```