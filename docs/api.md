# GAAIUS AICLOUD API Documentation

## GPU Rental API
- `GET /api/gpu` - List available GPUs
- `POST /api/gpu/rent` - Rent a GPU
- `GET /api/gpu/orders` - List rental orders

## AI Job API
- `POST /api/ai/job` - Submit AI job
- `GET /api/ai/job/{id}` - Get job status/results

## Blockchain API
- `GET /api/blockchain/account/{address}` - Get account info
- `POST /api/blockchain/transaction` - Submit transaction
- `GET /api/blockchain/mining` - Get mining jobs

## Music API
- `GET /api/music/tracks` - List tracks
- `GET /api/music/artist/{id}` - Get artist info
- `POST /api/music/stream/{track_id}` - Stream track

## Cloud Service API
- `GET /api/cloud/services` - List cloud services
- `POST /api/cloud/compute` - Request compute job
- `GET /api/cloud/storage` - List storage options

## Billing API
- `GET /api/billing/invoices` - List invoices
- `POST /api/billing/pay` - Pay invoice

## Orchestration API
- `POST /api/orchestration/task` - Submit orchestration task
- `GET /api/orchestration/task/{id}` - Get task status/logs

## Security
- All APIs require authentication (API key, OAuth, or JWT)
- Role-based access control enforced
