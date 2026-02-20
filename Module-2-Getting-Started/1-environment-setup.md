# Unit 1: Environment Setup

## Step 1: Install Prerequisites

### .NET SDK
Ensure you have .NET 8.0 or later installed:

```bash
dotnet --version
```

If not installed, download from [dotnet.microsoft.com](https://dotnet.microsoft.com/download).

### Azure CLI (optional but recommended)
```bash
# Install Azure CLI
winget install Microsoft.AzureCLI

# Login
az login
```

---

## Step 2: Create Your Project

```bash
# Create a new console application
dotnet new console -n PersistentAgentsDemo
cd PersistentAgentsDemo

# Add required NuGet packages
dotnet add package Azure.AI.Agents.Persistent
dotnet add package Azure.Identity
```

Your `.csproj` should include:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Azure.AI.Agents.Persistent" Version="1.1.0" />
    <PackageReference Include="Azure.Identity" Version="1.13.2" />
  </ItemGroup>
</Project>
```

---

## Step 3: Provision Azure AI Foundry

### Create an AI Foundry Project

1. Go to [Azure AI Foundry](https://ai.azure.com)
2. Create a new **Project** (or use an existing one)
3. Under **Deployments**, deploy a model (e.g., `gpt-4o`)
4. Note your **Project Endpoint** from the project overview page

### Get Your Endpoint

Your project endpoint looks like:
```
https://your-project-name.services.ai.azure.com
```

---

## Step 4: Configure Environment Variables

Set the required environment variables:

### Windows (Command Prompt)
```cmd
set PROJECT_ENDPOINT=https://your-project.services.ai.azure.com
set MODEL_DEPLOYMENT_NAME=gpt-4o
```

### Windows (PowerShell)
```powershell
$env:PROJECT_ENDPOINT = "https://your-project.services.ai.azure.com"
$env:MODEL_DEPLOYMENT_NAME = "gpt-4o"
```

### For persistent configuration, use User Environment Variables:
```powershell
[System.Environment]::SetEnvironmentVariable("PROJECT_ENDPOINT", "https://your-project.services.ai.azure.com", "User")
[System.Environment]::SetEnvironmentVariable("MODEL_DEPLOYMENT_NAME", "gpt-4o", "User")
```

---

## Step 5: Verify Connection

Create a minimal `Program.cs` to verify your setup:

```csharp
using Azure.AI.Agents.Persistent;
using Azure.Identity;

var projectEndpoint = Environment.GetEnvironmentVariable("PROJECT_ENDPOINT");
var modelDeploymentName = Environment.GetEnvironmentVariable("MODEL_DEPLOYMENT_NAME");

Console.WriteLine($"Endpoint: {projectEndpoint}");
Console.WriteLine($"Model: {modelDeploymentName}");

// Create the client — this validates your credentials
PersistentAgentsClient client = new(projectEndpoint, new DefaultAzureCredential());

Console.WriteLine("✓ Client created successfully!");
```

Run it:
```bash
dotnet run
```

Expected output:
```
Endpoint: https://your-project.services.ai.azure.com
Model: gpt-4o
✓ Client created successfully!
```

---

## Troubleshooting

| Error | Solution |
|-------|----------|
| `CredentialUnavailableException` | Run `az login` or sign in to Visual Studio |
| `403 Forbidden` | Check RBAC — your identity needs `Cognitive Services OpenAI User` role |
| `404 Not Found` | Verify your endpoint URL is correct |
| `Model not found` | Check your model deployment name matches |

---

**Next:** [Create Your First Agent →](2-create-first-agent.md)
