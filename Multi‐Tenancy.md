# Estrategia De Multi-Tenancy

Mecerka garantiza aislamiento de datos a nivel de base de datos.

Ejemplo:

Un provider solo puede ver pedidos que contienen sus productos:

where: {
  items: {
    some: {
      product: {
        providerId: currentUserId
      }
    }
  }
}

Esto evita fugas de datos entre proveedores.
