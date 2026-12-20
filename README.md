# ClientCC

ClientCC is the C# class library used by [Crédit Céleste](https://github.com/TLAD-Projets-BTS-SIO/CreditCeleste) to represent a garage customer. The `Client` class belongs to the `CreditCeleste` namespace.

## Build the library

1. Open `ClientCC.sln` in Visual Studio on Windows with the .NET desktop development workload and the .NET Framework 4.7.2 targeting pack.
2. Select **Debug** and build the solution. The output is `ClientCC/bin/Debug/ClientCC.dll`.
3. To use it with Crédit Céleste, keep this checkout in a folder named `ClientCC` next to the application checkout. The library has no executable entry point.

## Verify the public API

Reference the DLL from a .NET Framework 4.7.2 console project. Place this example inside `Main`.

```csharp
var client = new CreditCeleste.Client(42, "Ms", "Martin", "Julie");
client.setClient("Ms", "Durand", "Julie");
System.Console.WriteLine(client.getIDClient());
System.Console.WriteLine(client.getInfoClients());
```

Expected output

```text
42
Ms Durand Julie
```

The four-argument constructor assigns the customer number. `setClient` updates the title, last name and first name while keeping that number. Read individual fields with `getCivClient()`, `getNomClient()` and `getPrenomClient()`.

See [Client.cs](ClientCC/Client.cs) for the other constructors and their sample defaults.
