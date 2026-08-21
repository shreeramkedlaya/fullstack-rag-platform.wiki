# 🔧 Backend — Django API Gateway

## Project Configuration (`tutorial/`)
- **`settings.py`**: Configures CORS (`localhost:5173`), credentials, and the 4 MySQL databases via `db_router.py`.
- **Global Auth:** `IsAdminForDelete` permission globally protects the application.

## CustomerOrders App
The most complete feature module with sub-packages, a service layer, and session-based auth.
- **Customer Sub-module**: Manages `Customer` model and `SystemUser` model (which handles our custom session-based auth).
- **Orders Sub-module**: Manages `Order` model linked to Customers.
- **Services**: Uses `CustomerService` and `OrderService` for business logic, including bulk upserts.

## NotesCRUD & Tasks Apps
Standard Django apps utilizing DRF.
- **NotesCRUD**: Stores notes in `notesapp_db`. Uses `NotesCRUDDirectAPIView`.
- **Tasks**: Stores tasks in `task_management_db`. Uses `TaskCRUDAPIView`.

## AI Gateway App
- **`ai_gateway`**: Acts as a reverse proxy to the standalone AI Microservice on port 8001.
- Validates the Django session/token, injects the user's email and a hardcoded `INTERNAL_MICROSERVICE_KEY`, and forwards the request via Python's `requests` library.
