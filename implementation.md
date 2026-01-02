## ImmutableHub: Repo Append & Update Architecture

> The immutablehub architecture utilizes a state-managed flag system to maintain a "Version-of-Record" across an immutable storage layer.
> While the underlying content remains permanent and unchangeable (Write-Once)
>  the database layer provides a mutable pointer to the most recent state.

## Core Mechanism:  
 > The is_latest Strategy at the heart of the current implementation is a boolean-based indexing system.
> This allows the system to mirror traditional "update" behavior without ever deleting or modifying the original blocks since the data is immutable
```js
{

  // rest of the keys
  is_latest: <boolean>, // The primary state controller
  
}
```

## Lifecycle of a Repository Operation 
The system fetches only the entry where ```is_latest==true```
