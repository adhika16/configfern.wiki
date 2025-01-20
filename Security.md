# Security

## Encryption Features

- Uses AES encryption for sensitive values
- Encrypted values marked with "ENC:" prefix
- Encryption keys managed via environment variables

## Security Best Practices

### Key Management
- Use `CONFIG_ENCRYPTION_KEY` environment variable
- Never store encryption keys in version control
- Rotate keys regularly
- Use unique keys per environment

### File Handling
- Decrypted files are temporary
- Immediately delete plain-text configuration files
- Keep encrypted and decrypted files separate

### Access Control
- Restrict encryption key access
- Implement strict configuration file controls
- Use secure key distribution methods

[Back to Home](Home) 