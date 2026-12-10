# Mango E-Commerce Microservices

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=.net&logoColor=white)](https://dotnet.microsoft.com/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Web_API-512BD4?logo=.net&logoColor=white)](https://learn.microsoft.com/aspnet/core/)
[![SQL Server](https://img.shields.io/badge/SQL_Server-Database-CC2927?logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![Azure](https://img.shields.io/badge/Azure-Service_Bus-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/products/service-bus/)
[![Ocelot](https://img.shields.io/badge/Gateway-Ocelot-00A4EF)](https://github.com/ThreeMammals/Ocelot)

Mango is a modular e-commerce application built with ASP.NET Core and a microservices architecture. It demonstrates independent domain services, JWT authentication, an Ocelot API gateway, Entity Framework Core migrations, Azure Service Bus messaging, and Stripe payment integration.

## Features

- Product catalog with image support and administrative CRUD operations
- Coupon management and coupon-code application
- Shopping cart management
- Order creation, status management, and order history
- ASP.NET Core Identity authentication and JWT-based authorization
- Stripe checkout-session creation and validation
- Asynchronous email notifications and reward processing
- Centralized API routing through Ocelot
- SQL Server persistence with database migrations
- Azure Service Bus queues and topics for decoupled communication

## Architecture

```mermaid
flowchart LR
    Browser["Web Application<br/>Mango.Web"]
    Gateway["Ocelot API Gateway<br/>Port 7777"]
    Auth["Authentication API<br/>Port 7002"]
    Product["Product API<br/>Port 7000"]
    Coupon["Coupon API<br/>Port 7001"]
    Cart["Shopping Cart API<br/>Port 7003"]
    Order["Order API<br/>Port 7004"]
    Email["Email API<br/>Port 7299"]
    Reward["Reward API<br/>Port 7156"]
    SQL[("SQL Server<br/>Database per service")]
    ServiceBus["Azure Service Bus"]
    Stripe["Stripe"]

    Browser --> Gateway
    Browser --> Auth
    Gateway --> Product
    Gateway --> Coupon
    Gateway --> Cart
    Gateway --> Order

    Auth --> SQL
    Product --> SQL
    Coupon --> SQL
    Cart --> SQL
    Order --> SQL
    Email --> SQL
    Reward --> SQL

    Auth --> ServiceBus
    Cart --> ServiceBus
    Order --> ServiceBus
    ServiceBus --> Email
    ServiceBus --> Reward
    Coupon --> Stripe
    Order --> Stripe
```

## Project Structure

| Project | Responsibility | HTTPS local port |
|---|---|---|
| `Mango.Web` | MVC web application and user interface | `7167` |
| `Mango.GatewaySolution` | Ocelot API gateway | `7777` |
| `Mango.Services.AuthAPI` | Registration, login, ASP.NET Identity, and JWT | `7002` |
| `Mango.Services.ProductAPI` | Product catalog and administration | `7000` |
| `Mango.Services.CouponAPI` | Coupon CRUD and Stripe configuration | `7001` |
| `Mango.Services.ShoppingCartAPI` | Cart operations and cart-to-email requests | `7003` |
| `Mango.Services.OrderAPI` | Orders and Stripe checkout sessions | `7004` |
| `Mango.Services.EmailAPI` | Email queue and topic consumers | `7299` |
| `Mango.Services.RewardAPI` | Reward processing from order events | `7156` |
| `Mango.MessageBus` | Shared Azure Service Bus integration | — |

The solution separates applications into frontend, gateway, integration, and service areas, with one SQL Server database and EF Core context per domain in the local configuration.

## Technology Stack

- .NET 8 / ASP.NET Core
- MVC and Razor views
- Entity Framework Core
- SQL Server
- ASP.NET Core Identity
- JWT Bearer authentication
- Ocelot API Gateway
- Azure Service Bus
- Stripe.NET
- AutoMapper
- Swagger / OpenAPI

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server or SQL Server LocalDB
- Visual Studio 2022 or a compatible IDE
- An Azure Service Bus namespace for messaging features
- Stripe test credentials for payment features
- A development certificate for ASP.NET Core HTTPS

To install or trust the local HTTPS certificate:

```powershell
dotnet dev-certs https --trust
```

## Configuration

Non-secret settings are stored in the `appsettings.json` files. Supply database passwords and external-service credentials through .NET user secrets locally or environment variables in deployed environments.

Key configuration areas include:

- `ConnectionStrings:DefaultConnection` — SQL Server connection string
- `ApiSettings` — JWT secret, issuer, and audience
- `ServiceUrls` — service-to-service and web-to-service addresses
- `ServiceBusConnectionString` — Azure Service Bus namespace connection
- `TopicAndQueueNames` — queue and topic names
- `Stripe:SecretKey` — Stripe secret key

For local development, prefer .NET user secrets instead of storing credentials in source control:

```powershell
dotnet user-secrets init --project Mango.Services.AuthAPI
dotnet user-secrets set "ApiSettings:JwtOptions:Secret" "<your-jwt-secret>" --project Mango.Services.AuthAPI
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your-local-sql-server>" --project Mango.Services.AuthAPI
dotnet user-secrets set "ServiceBusConnectionString" "<your-service-bus-connection-string>" --project Mango.Services.AuthAPI
```

Set `ServiceBusConnectionString` for each producer or consumer project that needs messaging: `Mango.Services.AuthAPI`, `Mango.Services.OrderAPI`, `Mango.Services.ShoppingCartAPI`, `Mango.Services.EmailAPI`, and `Mango.Services.RewardAPI`. Initialize user secrets for each project before setting its values.

> **Security notice:** Review the repository configuration before running it. If any real SQL Server password, Azure Service Bus key, Stripe key, or JWT secret has previously been committed, revoke or rotate that credential and remove it from source control history.

## Database Setup

Each domain project starts migrations automatically during startup:

- `Mango_Auth`
- `Mango_Coupon`
- `Mango_Product`
- `Mango_ShoppingCart`
- `Mango_Order`
- `Mango_Email`
- `Mango_Reward`

Update the `DefaultConnection` value in each service to an accessible SQL Server instance. EF Core will apply the migrations available in that service's `Migrations` folder when the application starts.

## Running Locally

### Visual Studio

1. Open `Mango.sln`.
2. Configure the solution for multiple startup projects.
3. Start all required web projects in HTTPS profile mode.
4. Open the web application at `https://localhost:7167`.

At minimum, start the web application and the services used by its requested features. Start the gateway to exercise routed API calls.

### .NET CLI

Open separate terminals in the repository root and run:

```powershell
dotnet run --project Mango.Services.AuthAPI --launch-profile https
dotnet run --project Mango.Services.ProductAPI --launch-profile https
dotnet run --project Mango.Services.CouponAPI --launch-profile https
dotnet run --project Mango.Services.ShoppingCartAPI --launch-profile https
dotnet run --project Mango.Services.OrderAPI --launch-profile https
dotnet run --project Mango.Services.EmailAPI --launch-profile https
dotnet run --project Mango.Services.RewardAPI --launch-profile https
dotnet run --project Mango.GatewaySolution --launch-profile https
dotnet run --project Mango.Web --launch-profile https
```

Build all projects from the repository root:

```powershell
dotnet restore Mango.sln
dotnet build Mango.sln
```

## API Gateway

The gateway base URL is `https://localhost:7777`. Route configuration is maintained in [Mango.GatewaySolution/ocelot.json](Mango.GatewaySolution/ocelot.json).

Example gateway routes:

| Method | Gateway route | Downstream service |
|---|---|---|
| `GET` | `/api/product` | Product API |
| `GET`, `POST`, `PUT`, `DELETE` | `/api/coupon` and `/api/coupon/{id}` | Coupon API |
| `GET`, `POST` | `/api/cart/*` | Shopping Cart API |
| `GET`, `POST` | `/api/order/*` | Order API |

Protected gateway routes require a valid bearer token issued by the Authentication API.

## Azure Service Bus

The application uses the following names in the default configuration:

| Type | Name | Purpose |
|---|---|---|
| Queue | `registeruser` | New-user registration notification |
| Queue | `emailshoppingcart` | Shopping-cart email request |
| Topic | `OrderCreated` | Order-created event |
| Topic subscription | `OrderCreatedEmail` | Email processing |
| Topic subscription | `OrderCreatedRewardsUpdate` | Reward processing |

Create the topic and subscriptions, or update the names and connection settings consistently across the producer and consumer projects.

## Application Screens

<p>
  <img src="UI_Images/login.png" alt="Login page" width="49%">
  <img src="UI_Images/Register.png" alt="Registration page" width="49%">
</p>

<p>
  <img src="UI_Images/Products.png" alt="Products page" width="49%">
  <img src="UI_Images/Product_Detail.png" alt="Product details page" width="49%">
</p>

<p>
  <img src="UI_Images/ProductList_Admin.png" alt="Product administration" width="49%">
  <img src="UI_Images/EditProduct.png" alt="Edit product" width="49%">
</p>

<p>
  <img src="UI_Images/Coupons.png" alt="Coupons page" width="49%">
  <img src="UI_Images/OrderSummary.png" alt="Order summary" width="49%">
</p>

<p>
  <img src="UI_Images/ManageOrder.png" alt="Order management" width="49%">
</p>

## Testing

No automated test project is currently included. Before submitting a change, at minimum:

1. Restore dependencies.
2. Build `Mango.sln`.
3. Start the affected services and their dependencies.
4. Test the primary API and web flows.
5. Verify database migrations and external-integration error handling.

## Contributing

1. Create a focused feature or fix branch.
2. Keep service boundaries and configuration patterns consistent.
3. Do not commit passwords, API keys, connection strings, or other secrets.
4. Update configuration and this README when endpoints or ports change.
5. Build the solution and manually verify affected flows before opening a pull request.
