# Usage Guide

## Adding Configuration Entries

### Basic Configuration
```bash
# Add a simple configuration
configfern add --key "AppSettings:ApplicationName" --value "MyApp" --env "dev"
```

### Encrypted Configuration
```bash
# Add an encrypted connection string
configfern add --key "ConnectionStrings:DefaultConnection" --value "Server=localhost;Database=mydb" --env "dev" --encrypted
```

### Nested Configuration
```bash
# Add a nested configuration
configfern add --key "AppSettings:Features:EnableCache" --value "true" --env "prod"
```

## Managing Configurations

### List Configurations
View all configurations for an environment:
```bash
configfern list --env dev
```

### Compare Environments
Compare configurations between different environments:
```bash
configfern compare --env1 dev --env2 prod
```

### Validate Configurations
Ensure configuration integrity:
```bash
configfern validate --env dev
```

## Deployment Operations

### Basic Decryption
```bash
configfern decrypt --env prod
```

### Custom Output Path
```bash
configfern decrypt --env prod --output "./deploy/appsettings.json"
```

### Force Decryption (CI/CD)
```bash
configfern decrypt --env prod --force
```

[Back to Home](Home) 