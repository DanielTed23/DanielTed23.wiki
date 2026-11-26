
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