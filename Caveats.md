noicejs does not:

- work with frozen constructors, since it attaches a property to store dependencies.
  - this may change in the future if noice uses a shared weak map instead of properties