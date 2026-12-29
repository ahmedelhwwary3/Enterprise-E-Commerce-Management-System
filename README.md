# Enterprise E-Commerce Management System

An ASP.NET Core MVC application with two halves: an anonymous storefront (browse, cart,
checkout, order tracking, returns) and a permission-controlled back office (catalogue,
customers, orders, payments, shipments, couriers and staff accounts). Built with .NET 8,
EF Core, Dapper and SQL Server.

## What the system does

**Storefront (anonymous)**

- Product listing with filters and server-side paging, product details with variants and
  attributes.
- Cart with a selectable currency (kept in a cookie) and session-backed state.
- Checkout that creates an order and its items, with shipping provider and courier data.
- Order tracking by token, and return requests against delivered orders.

**Back office (permission-gated)**

- Products, categories, attributes, attribute values and variants, with image validation and
  unique-name checks.
- Orders, order items, order returns, payments, shipments, shipping providers and couriers.
- Customers and their addresses, countries and currencies.
- Staff accounts: users, roles, permissions, and role/permission assignment. Each permission
  code is its own authorization policy.

## Architecture

One web project, split by folder into four layers:

| Folder | Contents |
| --- | --- |
| `Controllers`, `Views`, `ViewModels` | MVC presentation. 17 controllers, 55 Razor views, `_Layout` and area layouts, partial views for reusable forms (`_ProductForm.cshtml`), AJAX endpoints returning JSON for search and uniqueness checks. |
| `Application` | Business layer, one folder per feature (`Products`, `Carts`, `Orders`, `Payments`, `Shipments`, `Users`, `Roles`, `Permissions`, ...). Each holds the service, its interface, `DTOs` and `Results`. |
| `Infrastructures` | Data access: `CommerceDbContext`, a generic `Repository<T>`, one repository per aggregate, `UnitOfWork`, EF Core entity configurations under `_Configurations`, and Dapper query classes (`ProductQuery`, `OrderQuery`, `CartQuery`, ...). |
| `Models` | Entities, including the Identity models: `ApplicationUser`, `ApplicationRole`, `ApplicationPermission`, `ApplicationRolePermission`, `ApplicationUserPermission`, `ApplicationUserRole`. |

`Global` holds shared constants (`GlobalStorage`, the `"Permission"` claim key), extension
methods and the cookie/session helpers.

Request flow: controller -> application service -> repository (through `IUnitOfWork`) ->
`CommerceDbContext` -> SQL Server. Read-heavy list screens go controller -> query class ->
Dapper -> stored procedure.

## Stack

- .NET 8, ASP.NET Core MVC with Razor views
- Entity Framework Core 8, SQL Server provider, code-first migrations
- Dapper for the paged search and detail queries
- ASP.NET Core Identity with custom user and role types
- AutoMapper for entity/DTO/ViewModel mapping
- Bootstrap, jQuery and jQuery validation (bundled under `wwwroot/lib`)

## Engineering decisions worth noting

- **Permissions are claims, and each permission code is a policy.** Permission rows are stored
  in the database and granted to roles and to individual users; at startup the permission codes
  are read and one policy per code is registered, requiring the `Permission` claim to hold that
  code. Controllers then declare intent, for example `[Authorize(Policy = "Products.Manage")]`,
  instead of listing roles. Adding a permission is a data change plus one attribute.
- **Two data-access paths on purpose.** Writes and entity loads go through EF Core repositories
  behind a unit of work; list screens with filtering, sorting and paging call stored
  procedures through Dapper and map straight into DTOs, so paging happens in SQL and no entity
  graph is materialised.
- **Transactions where several tables must agree.** `UnitOfWork.BeginTransactionAsync()` wraps
  the multi-step operations (role creation with its permissions, user creation with roles and
  permissions) so a partial grant cannot survive.
- **Change tracking is switched off for bulk work.** `OrderService` calls
  `ChangeAutoDetectChangesStatus(false)` while it builds an order and its items, then turns it
  back on before saving, which avoids a change-detection pass per added row.
- **Reads are no-tracking by default** in `Repository<T>` and the aggregate repositories
  (`AsNoTracking()`), with tracking used only where an update follows.
- **Antiforgery is global.** `AutoValidateAntiforgeryTokenAttribute` is registered as a filter,
  so every POST/PUT/DELETE is validated without per-action attributes.
- **Cookie and session hardening.** The cookie policy forces `HttpOnly`, `Secure` and
  `SameSite=Lax`; the application cookie sets login and access-denied paths with sliding
  expiration; Identity enforces 8-character passwords with digit, upper and lower case, unique
  email, and a 5-attempt lockout for 15 minutes.
- **Errors are pages, not stack traces.** `UseStatusCodePagesWithReExecute` routes status codes
  to `Error/Index`, and production adds an exception handler for 500s.

## How to run

Requirements: .NET 8 SDK, SQL Server, `dotnet-ef` tool.

1. Set the connection string `ConnectionStrings:CS` in `appsettings.json` (or
   `appsettings.Development.json`).
2. Create the schema from the migrations:

   ```bash
   dotnet ef database update
   ```

3. Create the stored procedures the query classes call (see the note below) and seed an admin
   account, a role and the permission codes your screens use.
4. Run:

   ```bash
   dotnet run
   ```

   The default route is `Shopping/Index`, so the storefront is the landing page. Back-office
   screens live under their controllers (`/Product`, `/Order`, `/User`, ...) and require a
   signed-in user whose role or account holds the matching permission.

## Database

- The schema is code-first: 42 EF Core migrations under `Migrations`, from `Initial` to the
  latest variant/product-image changes. There are no `.sql` scripts in the repository.
- `efpt.config.json` is the EF Core Power Tools configuration used to scaffold the entity
  classes from the existing database, which is why the models carry database-first annotations
  while the schema is also tracked as migrations.
- **The stored procedures are not in the repository.** The query classes call 15 procedures by
  name: `sp_SearchUserProducts`, `sp_SearchShoppingProducts`, `sp_GetShoppingDetailsByProductId`,
  `sp_InsertCart`, `sp_InsertOrder`, `sp_SearchUsers`, `sp_SearchCustomers`, `sp_SearchCouriers`,
  `sp_SearchPayments`, `sp_SearchOrderReturns`, `sp_SearchCourierAssignedOrders`,
  `sp_SearchCourierAvailableOrdersForAssignment`, `sp_SearchUserAssignedOrders`,
  `sp_GetCustomerDetailsById` and `sp_GetAllCountriesNameId`. A fresh clone needs those created
  separately, or the list, cart and checkout screens will fail.

## Notes

- Order confirmation email is stubbed: `EmailService` exists and is injected into
  `OrderService`, but the send path is commented out, so no mail leaves the app.
- No automated tests in the repository.
