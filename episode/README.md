# Episode Queries Directory

This directory contains GraphQL queries for fetching episode data from the Rick and Morty API.

## Files Structure

### Episode by ID Queries
These queries fetch specific episode details by their ID:

1. **episode-id-1.graphql** - Query for episode with ID 1
2. **episode-id-1-output.json** - Expected output for episode ID 1
3. **episode-id-2.graphql** - Query for episode with ID 2
4. **episode-id-2-output.json** - Expected output for episode ID 2
5. **episode-id-3.graphql** - Query for episode with ID 3
6. **episode-id-3-output.json** - Expected output for episode ID 3
7. **episode-id-4.graphql** - Query for episode with ID 4
8. **episode-id-4-output.json** - Expected output for episode ID 4

## Query Structure

### Single Episode Query
```graphql
query {
  episode(id: ID!) {
    id
    name
    air_date
    episode
  }
}