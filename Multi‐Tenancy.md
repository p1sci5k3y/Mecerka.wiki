# Multi-Tenancy Strategy

Mecerka ensures data isolation at database level.

Example:

Provider can only see orders containing their products:

where: {
  items: {
    some: {
      product: {
        providerId: currentUserId
      }
    }
  }
}

This guarantees no cross-provider data leakage.
