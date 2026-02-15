# Admin Governance

The ADMIN role provides system-level control.

## Capabilities

- Manage users
- Change roles
- Activate/block users
- Manage cities and categories
- View system metrics

## Metrics

Calculated using Prisma aggregates:

- Total Users
- Total Orders
- Total Revenue
- Providers vs Clients

All admin routes are protected with:

@UseGuards(JwtAuthGuard, RolesGuard)
@Roles(Role.ADMIN)
