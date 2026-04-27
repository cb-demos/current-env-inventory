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
| `artifact-url` | The URL of the artifact (e.g., Docker image URL) |
| `artifact-id` | The unique ID of the artifact |
| `environment-name` | Name of the environment |
| `resource-name` | Name of the resource/component |
| `component-id` | The component ID (resourceId) |

## Usage Example

```yaml
apiVersion: automation.cloudbees.io/v1alpha1
kind: workflow
name: artifact-lookup
on:
  workflow_dispatch:
jobs:
  lookup:
    steps:
      - name: Get current deployment version
        id: current-version
        uses: https://github.com/cb-demos/current-env-inventory
        with:
          organization-id: a6631ebd-98a6-4fed-a8bf-4268cd02cfb0
          environment-name: ld-march-hackers-prod
          artifact-name: hackers-auth
          api-token: ${{ secrets.UNIFY_PAT }}

      - name: Use the version
        uses: docker://alpine:latest
        run: |
          echo "Current version: ${{ steps.current-version.outputs.artifact-version }}"
          echo "Artifact URL: ${{ steps.current-version.outputs.artifact-url }}"
          echo "Artifact ID: ${{ steps.current-version.outputs.artifact-id }}"
          echo "Environment: ${{ steps.current-version.outputs.environment-name }}"
          echo "Resource: ${{ steps.current-version.outputs.resource-name }}"
          echo "Component ID: ${{ steps.current-version.outputs.component-id }}"
```

## How It Works

1. **Resolve Environment Name to ID**: The action first queries the CloudBees endpoints API to get all environments and finds the one matching the provided environment name
2. **Fetch Inventory**: It then queries the environments-inventory API endpoint, filtering by the resolved environment ID
3. **Find Artifact**: It searches through the inventory items to find the matching artifact name and extracts the component ID
4. **Fetch Artifact Details**: Using the component ID, it queries the artifact info API to get the artifact URL and ID for the specific version
5. **Return Results**: It returns the version, URL, ID, and metadata

## API Endpoints

The action calls three endpoints:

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

### 3. Get Artifact Details
```
GET https://api.cloudbees.io/v3/components/{component-id}/artifactinfos
```

With query parameters:
- `pagination.page_length`: Number of artifacts to fetch (100)
- `pagination.page`: Page number (always 1)
