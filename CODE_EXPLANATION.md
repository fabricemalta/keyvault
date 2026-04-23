# Azure Key Vault Application - Code Explanation

## Overview
This C# console application demonstrates how to interact with **Azure Key Vault**, a cloud service used to securely store and manage sensitive information like passwords, API keys, and secrets.

---

## Table of Contents
1. [Imports and Setup](#imports-and-setup)
2. [Authentication](#authentication)
3. [Main Menu System](#main-menu-system)
4. [Creating Secrets](#creating-secrets)
5. [Listing Secrets](#listing-secrets)
6. [Error Handling](#error-handling)

---

## Imports and Setup

```csharp
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;

string KeyVaultUrl = "https://mykeyvaultname25541.vault.azure.net/";
```

### What's happening:
- **Using statements**: Import necessary libraries from Azure SDK
  - `Azure.Identity`: Provides authentication mechanisms
  - `Azure.Security.KeyVault.Secrets`: Allows interaction with Key Vault secrets
- **KeyVaultUrl**: The endpoint URL of your Azure Key Vault instance (this is where your secrets are stored)

### Key Concept:
The URL is specific to your Azure subscription. Each organization has a unique Key Vault endpoint.

---

## Authentication

```csharp
DefaultAzureCredentialOptions options = new()
{
    ExcludeEnvironmentCredential = true,
    ExcludeManagedIdentityCredential = true
};

var client = new SecretClient(new Uri(KeyVaultUrl), new DefaultAzureCredential(options));
```

### What's happening:
1. **DefaultAzureCredentialOptions**: Configures how the application will authenticate
   - `ExcludeEnvironmentCredential = true`: Don't use environment variables for credentials
   - `ExcludeManagedIdentityCredential = true`: Don't use Azure Managed Identity
   - This is useful for local development and testing

2. **SecretClient**: Creates a client object that can communicate with Azure Key Vault
   - Takes two parameters:
     - The Key Vault URL
     - Authentication credentials (`DefaultAzureCredential`)

### Key Concept:
This is a secure way to authenticate without hardcoding passwords or secrets in your code.

---

## Main Menu System

```csharp
while (true)
{
    Console.Clear();
    Console.WriteLine("\nPlease select an option:");
    Console.WriteLine("1. Create a new secret");
    Console.WriteLine("2. List all secrets");
    Console.WriteLine("Type 'quit' to exit");
    Console.Write("Enter your choice: ");

    string? input = Console.ReadLine()?.Trim().ToLower();
    
    if (input == "quit")
    {
        Console.WriteLine("Goodbye!");
        break;
    }

    switch (input)
    {
        case "1":
            await CreateSecretAsync(client);
            break;
        case "2":
            await ListSecretsAsync(client);
            break;
        default:
            Console.WriteLine("Invalid option. Please enter 1, 2, or 'quit'.");
            break;
    }
}
```

### What's happening:
1. **while (true)**: Creates an infinite loop that keeps the application running
2. **Console.Clear()**: Clears the screen for a clean display
3. **User Input**: Reads what the user types and converts it to lowercase for easier comparison
4. **Switch Statement**: Routes the user to different functions based on their choice
5. **?.Trim().ToLower()**: 
   - `?.` prevents errors if user just presses Enter
   - `Trim()` removes whitespace
   - `ToLower()` converts to lowercase for consistent comparison

### Key Concept:
This pattern is common in console applications—display menu → get input → execute action → repeat.

---

## Creating Secrets

```csharp
async Task CreateSecretAsync(SecretClient client)
{
    try
    {
        Console.Clear();
        Console.WriteLine("\nCreating a new secret...");
        
        Console.Write("Enter secret name: ");
        string? secretName = Console.ReadLine()?.Trim();

        if (string.IsNullOrEmpty(secretName))
        {
            Console.WriteLine("Secret name cannot be empty.");
            return;
        }
        
        Console.Write("Enter secret value: ");
        string? secretValue = Console.ReadLine()?.Trim();

        if (string.IsNullOrEmpty(secretValue))
        {
            Console.WriteLine("Secret value cannot be empty.");
            return;
        }

        var secret = new KeyVaultSecret(secretName, secretValue);
        await client.SetSecretAsync(secret);

        Console.WriteLine($"Secret '{secretName}' created successfully!");
        Console.WriteLine("Press Enter to continue...");
        Console.ReadLine();
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error creating secret: {ex.Message}");
    }
}
```

### What's happening:
1. **async Task**: This is an asynchronous function (it can take time without freezing the app)
2. **try-catch block**: Wraps the code to handle any errors gracefully
3. **Input Validation**: 
   - Checks if the user entered something
   - Shows an error if the input is empty and returns (exits the function)
4. **KeyVaultSecret**: Creates a secret object with a name and value
5. **await client.SetSecretAsync()**: Sends the secret to Azure Key Vault asynchronously
6. **String Interpolation** (`$"..."`): Allows embedding variables directly in strings using `{}`

### Key Concepts:
- **Async/await**: Allows the application to wait for Key Vault without blocking other operations
- **Validation**: Always check user input before processing
- **Error Handling**: Catches and displays errors without crashing the app

---

## Listing Secrets

```csharp
async Task ListSecretsAsync(SecretClient client)
{
    try
    {
        Console.Clear();
        Console.WriteLine("Listing all secrets in the Key Vault...");
        Console.WriteLine("----------------------------------------");

        var secretProperties = client.GetPropertiesOfSecretsAsync();
        bool hasSecrets = false;

        await foreach (var secretProperty in secretProperties)
        {
            hasSecrets = true;
            try
            {
                var secret = await client.GetSecretAsync(secretProperty.Name);
                
                Console.WriteLine($"Name: {secret.Value.Name}");
                Console.WriteLine($"Value: {secret.Value.Value}");
                Console.WriteLine($"Created: {secret.Value.Properties.CreatedOn}");
                Console.WriteLine("----------------------------------------");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error retrieving secret '{secretProperty.Name}': {ex.Message}");
                Console.WriteLine("----------------------------------------");
            }
        }

        if (!hasSecrets)
        {
            Console.WriteLine("No secrets found in the Key Vault.");
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error listing secrets: {ex.Message}");
    }
    Console.WriteLine("Press Enter to continue...");
    Console.ReadLine();
}
```

### What's happening:
1. **GetPropertiesOfSecretsAsync()**: Retrieves metadata about all secrets (not the actual values yet)
2. **await foreach**: Asynchronously loops through each secret property
3. **GetSecretAsync()**: Retrieves the actual secret details including the value
4. **hasSecrets flag**: Tracks whether any secrets were found to show an appropriate message
5. **Nested try-catch**: Catches errors for individual secrets so one bad secret doesn't stop the listing

### Key Concept:
This demonstrates the two-step process: Get secret metadata → Get the actual secret value. This is how Azure Key Vault works for security reasons.

---

## Error Handling

The application uses **try-catch blocks** throughout to handle errors gracefully:

```csharp
try
{
    // Code that might fail
}
catch (Exception ex)
{
    // Display the error message to the user
    Console.WriteLine($"Error: {ex.Message}");
}
```

### Why this matters:
- Prevents the application from crashing
- Provides helpful error messages to users
- Allows debugging by showing what went wrong

---

## Key Learning Points for Students

| Concept | Explanation |
|---------|-------------|
| **Azure Key Vault** | Secure cloud storage for secrets and sensitive data |
| **Authentication** | The `DefaultAzureCredential` handles security automatically |
| **Async/Await** | Allows operations to run without blocking the user interface |
| **Menu System** | While loop with switch statement is a common CLI pattern |
| **Input Validation** | Always check user input before using it |
| **Error Handling** | Try-catch blocks prevent crashes and improve user experience |
| **String Interpolation** | Using `$"text {variable}"` makes strings more readable |
| **Enumerables** | Using `foreach` to iterate through collections of data |

---

## Running the Application

Before running this application, ensure you have:
1. An Azure account and a Key Vault instance
2. The correct URL configured in the code
3. Proper authentication set up

Then simply run:
```
dotnet run
```

---

## Security Best Practices Demonstrated

1. ✅ **No hardcoded secrets** - Uses Azure Key Vault instead
2. ✅ **Proper authentication** - Uses `DefaultAzureCredential`
3. ✅ **Error handling** - Doesn't expose sensitive information in errors
4. ✅ **Input validation** - Checks user input before processing
5. ✅ **Secure credentials** - Credentials are never stored in code or files

