# spando

Spando: webapp (PWA) per tracciare e stimare il ciclo mestruale. Un solo repository con due moduli:

- [`spando-be/`](spando-be): backend (Quarkus), conserva i giorni registrati di ogni utente e riceve le modifiche fatte offline;
- [`spando-fe/`](spando-fe): frontend (Vue, PWA), calcola la stima delle prossime occorrenze, così funziona anche senza rete.

- Documentazione: [`docs/`](docs/README.md)
- Stack e convenzioni comuni: `vitalegi/platform-3`
- Per sviluppare: [`CLAUDE.md`](CLAUDE.md) (comandi e regole)
