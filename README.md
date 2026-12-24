# Zajedničke provjere

Provjere koje pozivaju repozitoriji organizacije ductura. Ovdje nema planova, odluka ni podataka.

| Tok | Što radi |
| --- | --- |
| `ci-ok.yml` | jedan obvezni status, zelen samo kad su uspjeli svi poslovi |
| `ci-node.yml` | instalacija i skripte Node projekta |
| `secret-scan.yml` | traži tajne u cijeloj povijesti |
| `dependency-review.yml` | nove ovisnosti: ranjivosti i licence |
| `osv-scan.yml` | ranjivosti u zaključanim ovisnostima |
| `engineering-gate.yml` | presude pregleda na točnom headu |
| `tests-table.yml` | tablica testova u opisu PR-a |
| `mutate.yml` | mutacijski testovi |
| `scorecard.yml` | OpenSSF Scorecard |
| `promote-production.yml`, `production-pr-guard.yml` | prelazak na produkcijsku granu |

`self-test.yml` provjerava sve tokove, i to da znaju biti crveni. `packages/` su zajedničke postavke alata, a `scripts/new-repo` stvara početne datoteke novog repozitorija.

Pozivaju se punim SHA-om od 40 znakova. Promjena toka traži zelen `ci-ok` i neovisan pregled.
