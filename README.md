# BankSystem.Common

Shared library for BankSystem microservices.

## Contents
- Configuration models
- Email sender (SendGrid)
- Cryptography utilities
- RDS IAM authentication helper
- Validation utilities

## Usage

### As NuGet Package
```xml
<PackageReference Include="BankSystem.Common" Version="1.0.0" />
```

### As Git Submodule
```bash
git submodule add https://github.com/YOUR_ORG/banksystem-common.git src/BankSystem.Common
```

## Version History
- 1.0.0 - Initial release with RDS IAM auth support
