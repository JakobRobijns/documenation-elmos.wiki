Dotnet is een platform van Microsoft voor het ontwikkelen van applicaties voor Windows, web, mobiele apparaten en cloud. Hier zijn enkele van de belangrijkste termen die gebruikt worden in de context van dotnet:
- .NET Framework: Dit is het originele dotnet-platform, dat wordt gebruikt om applicaties voor Windows te ontwikkelen.
- .NET Core: Dit is een nieuwe, kleinere en meer flexibele versie van het dotnet-platform, dat kan worden gebruikt om applicaties voor Windows, Linux en Mac te ontwikkelen.
- ASP.NET: Dit is een framework voor het ontwikkelen van web-applicaties met dotnet.
- C#: Dit is een programmeertaal die speciaal is ontwikkeld voor dotnet, en die veel wordt gebruikt voor het ontwikkelen van applicaties met dotnet.
- Visual Studio: Dit is de officiële ontwikkelomgeving van Microsoft voor dotnet, waarmee je dotnet-applicaties kunt ontwikkelen, testen, deponeren en uitvoeren.
- .NET Standard: Dit is een set van standaarden die worden ondersteund door zowel .NET Framework als .NET Core, waardoor code die is geschreven voor .NET Standard kan worden gebruikt in zowel .NET Framework- als .NET Core-applicaties.
- Entity Framework: Dit is een ORM (object-relational mapper) voor dotnet, die wordt gebruikt om data uit een databank te laden en te beheren in je dotnet-applicatie.
- NuGet: Dit is een package manager voor dotnet, die je kunt gebruiken om externe bibliotheken en dependencies te installeren en te beheren in je dotnet-projecten.
- Roslyn: Dit is een open source .NET compiler platform, dat wordt gebruikt door dotnet-tools zoals Visual Studio om code te analyseren, te compileren en te transformeren.
- ASP.NET MVC: Dit is een web-application framework voor dotnet, dat de Model-View-Controller-architectuur gebruikt om web-applicaties te ontwikkelen.

Er zijn natuurlijk veel meer termen die gebruikt worden in de context van dotnet, afhankelijk van het specifieke doel en de aard van je project. Het is belangrijk om vertrouwd te raken met de belangrijkste dotnet-termen om te kunnen werken met dotnet en om te kunnen profiteren van het platform.

## Entity Framework
Entity Framework is een ORM (object-relational mapper) voor dotnet, dat wordt gebruikt om data uit een databank te laden en te beheren in je dotnet-applicatie. ORM's maken het gemakkelijker om te werken met databases in je dotnet-applicaties, door het gebruik van objecten in plaats van SQL-queries.

Met Entity Framework kun je bijvoorbeeld data ophalen uit een databank door het maken van LINQ-query's (Language-Integrated Query) op objecten in je applicatie, in plaats van SQL-queries te schrijven. Dit maakt het gemakkelijker om data te werken en te beheren in je dotnet-applicatie, en om te profiteren van de voordelen van object-georiënteerd programmeren.

Entity Framework biedt ook mogelijkheden voor het maken van aanpassingen aan de databankstructuur, zoals het toevoegen, wijzigen of verwijderen van tabellen en kolommen. Deze aanpassingen kunnen worden gemaakt met behulp van code-first migrations, waardoor je de databankstructuur kunt aanpassen zonder dat je daarvoor SQL-queries hoeft te schrijven.

In het algemeen is Entity Framework een handig hulpmiddel voor dotnet-ontwikkelaars die willen werken met databases in hun applicaties, en die willen profiteren van de voordelen van object-georiënteerd programmeren.

### voorbeeld
#### data ophalen uit een databank
Om data op te halen uit een databank, kun je LINQ-query's maken op objecten in je dotnet-applicatie. Bijvoorbeeld:
```cs
using (var context = new ApplicationDbContext())
{
    var customers = context.Customers
        .Where(c => c.Country == "Belgium")
        .OrderBy(c => c.Name)
        .ToList();
}
```

In dit voorbeeld worden klantgegevens opgehaald uit de databank met behulp van LINQ-query's op de Customers-tabel. Dit maakt het gemakkelijker om data te werken en te beheren in je dotnet-applicatie, zonder dat je SQL-queries hoeft te schrijven.

Om aanpassingen aan de databankstructuur te maken, kun je code-first migrations gebruiken in Entity Framework. Bijvoorbeeld:

```cs
using (var context = new ApplicationDbContext())
{
    context.Database.Migrate();
}
```
In dit voorbeeld worden de aanpassingen die zijn gemaakt aan de databankstructuur automatisch toegepast op de databank, zodat deze in sync blijft met de code van je dotnet-applicatie. Dit maakt het gemakkelijker om aanpassingen aan de databankstructuur te maken zonder dat je daarvoor SQL-queries hoeft te schrijven.

#### data opslaan in een databank
Om data op te slaan in een databank, kun je gebruik maken van de DbContext-klas in Entity Framework. Bijvoorbeeld:

```cs
using (var context = new ApplicationDbContext())
{
    var customer = new Customer
    {
        Name = "John Doe",
        Email = "john.doe@example.com",
        Country = "Belgium"
    };

    context.Customers.Add(customer);
    context.SaveChanges();
}
```

In dit voorbeeld wordt een nieuwe klant aangemaakt en opgeslagen in de databank met behulp van Entity Framework. Dit maakt het gemakkelijker om data op te slaan in een databank zonder dat je daarvoor SQL-queries hoeft te schrijven.

Om aanpassingen aan de data in een databank te maken, kun je gebruik maken van de DbSet-klas in Entity Framework. Bijvoorbeeld:

```cs
using (var context = new ApplicationDbContext())
{
    var customer = context.Customers.Find(1);
    customer.Name = "Jane Doe";

    context.SaveChanges();
}
```
In dit voorbeeld wordt de naam van een klant aangepast in de databank met behulp van Entity Framework. Dit maakt het gemakkelijker om aanpassingen aan de data te doen.

#### Tabellen maken
In Entity Framework kun je een tabel aanmaken door gebruik te maken van code-first migrations. Dit betekent dat je de structuur van de tabel in de code van je dotnet-applicatie definieert, en dat Entity Framework deze structuur vervolgens gebruikt om de tabel in de databank aan te maken.

Om dit te doen, moet je eerst een klasse maken die de structuur van de tabel in de code van je dotnet-applicatie representeert. Dit wordt meestal een "entity" genoemd, en is een object dat correspondeert met een rij in de tabel. Bijvoorbeeld:

```cs
public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
    public string Country { get; set; }
}
```
In dit voorbeeld is er een Customer-klasse gedefinieerd, die de structuur van de Customers-tabel in de databank representeert. Deze klasse bevat de velden die aanwezig zijn in de tabel, zoals Id, Name, Email en Country.

Vervolgens moet je een DbContext-klasse maken, die de databankconnectie en de entity-klassen bevat die je in je dotnet-applicatie gebruikt. Bijvoorbeeld:

```cs
public class ApplicationDbContext : DbContext
{
    public DbSet<Customer> Customers { get; set; }
}
```
In dit voorbeeld is er een ApplicationDbContext-klasse gedefinieerd, die een DbSet bevat voor de Customer-entity. Dit betekent dat Entity Framework de Customers-tabel in de databank kan aanmaken op basis van de structuur van de Customer-klasse.

Tenslotte moet je code-first migrations gebruiken om de aanpassingen aan de databankstructuur toe te passen. Dit kun je doen door het uitvoeren van een migratiecommando in de dotnet-CLI (command line interface), zoals dit:

```cs
dotnet ef migrations add InitialCreate
dotnet ef database update
```
In dit voorbeeld voert het eerste commando een migratie uit met de naam "InitialCreate", en het tweede commando past de aanpassingen aan de databankstructuur toe op de databank. Hierdoor wordt de Customers-tabel aangemaakt in de databank, op basis van de structuur van de Customer-klasse.