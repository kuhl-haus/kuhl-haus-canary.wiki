# Overview
The CONFIG_API feature enables kuhl-haus-canary to load configuration data from API endpoints rather than local JSON files. This enhancement supports integration with the kuhl-haus-magpie API service while maintaining backward compatibility with the existing file-based configuration approach.

# Configuration

## Environment Variables

* `CONFIG_API`: When set, configuration will be loaded from API endpoints. When not set, the system falls back to loading from local JSON files.

# Architecture
The implementation introduces a new helper module (canary_configs.py) that centralizes configuration retrieval logic, supporting both API-based and file-based configuration sources.

## Key Components

### Configuration Helper Module (`canary_configs.py`)

* Provides unified interface for configuration retrieval
* Implements fallback mechanism between API and file sources
* Exposes helper functions:
  * `get_endpoints()`: Retrieves endpoint configurations
  * `get_default_resolver_list()`: Retrieves DNS resolver configurations
* Integration with kuhl-haus-magpie API
  * When CONFIG_API is set, configuration data is fetched from the magpie service
  * Docker compose configuration includes magpie service details


# Usage

## API Mode
To use API-based configuration:
```
# Set the environment variable
export CONFIG_API="https://magpie.my-domain.com/api"

# Run the canary service
docker-compose up canary
```

File Mode (Legacy)
To use file-based configuration:
```
# Ensure CONFIG_API is not set
unset CONFIG_API

# Run the canary service
docker-compose up canary
```

## API Endpoints
When operating in API mode, the system expects the following endpoints to be available:

* Endpoint configuration API
* DNS resolver list API

Each endpoint should return JSON data in the format compatible with the existing file-based configuration structure.

## Implementation Details
The pull request ([PR #14](https://github.com/kuhl-haus/kuhl-haus-canary/pull/14)) implements this feature by:

1. Refactoring the canary script to support API-based configuration
2. Updating models to work with both configuration sources
3. Streamlining DNS resolver list loading with an additional name property
4. Updating tests to use the new helper functions instead of directly reading files


## Fallback Mechanism
If the API endpoints are unavailable or return errors when `CONFIG_API` is set, the system will log appropriate error messages. For critical configurations, consider implementing additional fallback mechanisms to ensure service reliability.

## Testing
Tests have been updated to patch and use the new helper functions instead of directly reading files, ensuring that both configuration methods are properly tested.