# BankSystem.Common

Shared library for BankSystem microservices containing common utilities, configurations, and helpers.

## Overview

This library provides shared functionality across all BankSystem microservices including:
- Configuration models and constants
- Database utilities with RDS IAM authentication
- Email services (SendGrid integration)
- Cryptography and security utilities
- Auto-mapping configurations
- Common validation utilities

## Contents

### Configuration
- **GlobalConstants.cs** - Application-wide constants
- **ModelConstants.cs** - Model validation constants
- **Configuration/** - Configuration models and helpers

### Database
- **RDS IAM Authentication** - Helper for AWS RDS IAM-based authentication
- **Database utilities** - Common database operations and helpers

### Email
- **EmailMessages.cs** - Email template constants
- **EmailSender/** - SendGrid email service integration
- **NotificationMessages.cs** - Notification message templates

### Security
- **Cryptography utilities** - Encryption/decryption helpers
- **Utils/** - Common utility functions

### Auto-Mapping
- **AutoMapping/** - AutoMapper profile configurations

## Usage

### As Project Reference
```xml
<ItemGroup>
  <ProjectReference Include="../BankSystem.Common/BankSystem.Common.csproj" />
</ItemGroup>
```

### As NuGet Package
```xml
<PackageReference Include="BankSystem.Common" Version="1.0.0" />
```

### As Git Submodule
```bash
# Add as submodule to your microservice
git submodule add https://github.com/YOUR_ORG/banksystem-common.git src/BankSystem.Common
git submodule update --init --recursive
```

## Examples

### RDS IAM Authentication
```csharp
using BankSystem.Common.Database;

// Configure in Startup.cs
services.AddDbContext<MyDbContext>(options =>
{
    var connectionString = RdsIamAuthHelper.GetConnectionString(
        rdsEndpoint: Configuration["RdsAuthentication__RdsEndpoint"],
        dbUser: Configuration["RdsAuthentication__DbUser"],
        region: Configuration["RdsAuthentication__AwsRegion"]
    );
    options.UseSqlServer(connectionString);
});
```

### Email Service
```csharp
using BankSystem.Common.EmailSender;

// Send email
await emailSender.SendEmailAsync(
    to: "user@example.com",
    subject: EmailMessages.WelcomeSubject,
    htmlContent: EmailMessages.WelcomeBody
);
```

### Using Constants
```csharp
using BankSystem.Common;

// Access global constants
var maxNameLength = ModelConstants.MaxNameLength;
var minPasswordLength = GlobalConstants.MinPasswordLength;
```

## Dependencies

- .NET Core 3.1
- AWS SDK for .NET
- SendGrid SDK
- AutoMapper

## Development

### Building
```bash
cd src/BankSystem.Common
dotnet build
```

### Running Tests
```bash
dotnet test tests/BankSystem.Common.Tests/
```

## Used By

This library is referenced by:
- **banksystem-web** - Main banking web application
- **banksystem-centralapi** - Central API service
- **banksystem-demoshop** - Demo shop application

## Configuration

The library expects certain configuration values in `appsettings.json`:

```json
{
  "RdsAuthentication": {
    "UseIamAuthentication": true,
    "RdsEndpoint": "your-rds-endpoint.region.rds.amazonaws.com:3306",
    "DbUser": "your_db_user",
    "AwsRegion": "us-east-1",
    "FallbackPassword": "fallback-password-from-secrets"
  },
  "SendGrid": {
    "ApiKey": "your-sendgrid-api-key",
    "FromEmail": "noreply@example.com",
    "FromName": "BankSystem"
  }
}
```

## Version History

- **1.0.0** - Initial release with RDS IAM auth support
- **1.1.0** - Added email service integration
- **1.2.0** - Enhanced security utilities
- **1.3.0** - Added auto-mapping configurations

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

MIT
