# ShopSphere Architecture

## Service Ports

| Service | Port |
|---|---:|
| API Gateway | 3000 |
| User Service | 3001 |
| Product Service | 3002 |
| Order Service | 3003 |
| Payment Service | 3004 |
| Notification Service | 3005 |

## Database Ownership

| Service | MongoDB Database |
|---|---|
| User | shopsphere_users |
| Product | shopsphere_products |
| Order | shopsphere_orders |
| Payment | shopsphere_payments |
| Notification | shopsphere_notifications |

## Communication

- Client to API Gateway: REST
- API Gateway to services: HTTP
- Service events: RabbitMQ
- Caching: Redis

## Architecture Principles

1. Independent services.
2. Independent database ownership.
3. Clear API contracts.
4. Centralized request routing.
5. Asynchronous event communication.
6. Fault tolerance and observability.
