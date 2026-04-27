# Current Environment Inventory Action

This CloudBees Unify action retrieves the currently deployed artifact version for a specific component in a given environment.

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `organization-id` | The CloudBees organization ID | Yes | - |
| `environment-name` | The CloudBees environment name to query | Yes | - |
| `artifact-name` | The artifact name to find the version for | Yes | - |
| `api-token` | CloudBees API Personal Access Token | Yes | - |
| `page-length` | Number of inventory items to fetch per page | No | `50` |

## Outputs

| Output | Description |
|--------|-------------|
| `artifact-version` | The version of the artifact deployed in the specified environment |
| `environment-name` | Name of the environment |
| `resource-name` | Name of the resource/component |

## Usage Example

```yaml
steps:
  - name: Get current deployment version
    id: current-version
    uses: ./.cloudbees/actions/current-env-inventory
    with:
      organization-id: 'a6631ebd-98a6-4fed-a8bf-4268cd02cfb0'
      environment-name: 'ld-march-hackers-prod'
      artifact-name: 'hackers-auth'
      api-token: ${{ cloudbees.api.token }}

  - name: Use the version
    run: |
      echo "Current version: ${{ steps.current-version.outputs.artifact-version }}"
      echo "Environment: ${{ steps.current-version.outputs.environment-name }}"
      echo "Resource: ${{ steps.current-version.outputs.resource-name }}"
```

## How It Works

1. **Resolve Environment Name to ID**: The action first queries the CloudBees endpoints API to get all environments and finds the one matching the provided environment name
2. **Fetch Inventory**: It then queries the environments-inventory API endpoint, filtering by the resolved environment ID
3. **Find Artifact**: It searches through the inventory items to find the matching artifact name
4. **Extract Version**: It extracts the deployed version for the specified artifact and environment
5. **Return Results**: It returns the version along with environment and resource metadata

## API Endpoints

The action calls two endpoints:

### 1. Get Environment ID from Name
```
GET https://api.cloudbees.io/v1/resources/{organization-id}/endpoints
```

With query parameters:
- `filter.contributionTypes`: `cb.platform.environment`
- `parents`: `true`
- `pagination.pageLength`: `1000`

### 2. Get Environment Inventory
```
GET https://api.cloudbees.io/v3/organizations/{organization-id}/environments-inventory
```

With query parameters:
- `pagination.page_length`: Number of items per page (default: 50)
- `pagination.page`: Page number (always 1)
- `filter.environmentIds`: The resolved environment ID
