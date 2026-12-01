
Fluent API

Vi bruger Fluent API i Entity Framework Core til at konfigurere vores databasetabeller, herunder Primary Keys, Foreign Keys, relationer og datatyper.

```csharp
builder.HasKey(x => x.Id);

builder.Property(x => x.Name)
    .IsRequired()
    .HasMaxLength(100);
```


***


FluentValidation

Vi bruger FluentValidation til at validere brugerens input, inden data behandles eller gemmes i databasen.


```csharp
RuleFor(x => x.Name)
    .NotEmpty()
    .MaximumLength(100);
```


***



# FluentValidation 
– Validering af brugerens input - vis fx vores API ligger åbent så man ikke bare kan smide alt muligt ind 



# Fluent API
 – Konfiguration af databasen - sørge for det der kommer ind i databasen  



 
