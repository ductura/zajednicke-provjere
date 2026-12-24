# Zajedničke provjere

Provjere koje pozivaju repozitoriji organizacije ductura. Ovdje nema planova, odluka ni podataka.

| Tok | Što radi |
| --- | --- |
| `ci-ok.yml` | jedan obvezni status, zelen samo kad su uspjeli svi poslovi |
| `ci-node.yml` | instalacija i skripte Node projekta |
| `secret-scan.yml` | traži tajne u cijeloj povijesti |
| `dependency-review.yml` | nove ovisnosti: ranjivosti i licence |
| `engineering-gate.yml` | presude pregleda na točnom headu |

Pozivaju se punim SHA-om od 40 znakova. Promjena toka traži zelen `ci-ok` i neovisan pregled.
