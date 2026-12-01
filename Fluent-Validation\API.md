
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

Vi bruger FluentValidation til at sikre, at vores API kun accepterer gyldige data.

Hvis vores API ligger på nettet, kan en bruger sende requests direkte til vores API uden at bruge vores hjemmeside eller app.

For at brugeren ikke bare kan sende hvad som helst ind, har vi opsat valideringsregler i vores backend, som kontrollerer de data, brugeren sender.

På den måde undgår vi at gemme ugyldige data i vores database.



# Fluent API
 – Konfiguration af databasen - sørge for det der kommer ind i databasen  



 
