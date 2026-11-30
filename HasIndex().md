Det skyldes, at .HasIndex() opretter et indeks i databasen, som fungerer lidt ligesom et register i en bog.

Uden et indeks kan SQL Server være nødt til at gennemgå alle rækker i tabellen for at finde et bestemt UserId.

Med et indeks kan SQL Server bruge indekset til hurtigere at finde den ønskede række.

<img width="746" height="363" alt="image" src="https://github.com/user-attachments/assets/59ee83a4-8bdb-445d-bc40-1034e8fde19e" />
