# Diario

## Stato attuale

*Aggiornato il 29/11/2026.*

- **Sessione 1 del piano fatta.** Repository pubblico `SimoneP91/angfony` su GitHub. Si lavora
  solo su `main`; commit e push li fa Claude quando l'utente dice "salva". Per ora c'è solo la
  documentazione: non c'è ancora codice.
- **Si lavora sul server**, in `~/progetti/angfony`, aperto dal PC con VS Code Remote - SSH. Claude
  Code gira nella finestra remota.
  - Push su GitHub con una deploy key con scrittura: soprannome `github-angfony` in
    `~/.ssh/config`.
  - `CLAUDE.local.md` è stato copiato a mano con `scp` (non è in git).
- La vecchia cartella sul PC (`cassetto`) **non va più usata**: si cancella quando il server è
  collaudato.

**Prossimi passi:**

1. **Sessione 2**: Docker sul server (nginx, PHP-FPM, MySQL con limite di memoria). I file li
   scrive Claude, commentati; l'utente li legge, lancia i comandi e
   li rispiega. Porta di sviluppo fuori dalla fascia 81xx.
2. **Sessione 3**: Symfony 8.x installato in `backend/` (`symfony/skeleton:"8.*"`).

## Sessioni

Una voce per sessione, la più recente in alto: cosa abbiamo fatto, cosa è stato chiaro, cosa va
ripassato e da dove ripartire.

### 28–29/11/2026: il piano e la sessione 1

- **Piano rifatto.** Obiettivo: "sapere di cosa si parla" il 18/1, non un'app finita. Circa 30
  sessioni da un'ora scarsa, a fette verticali (un pezzo di backend, poi l'Angular che lo usa).
  Sviluppo sul server di casa. Nome: **Angfony**. Niente glossario. Dettagli e motivi in
  [progetto.md](progetto.md#decisioni-prese).
- **Sessione 1a (PC)**: `git init`, nome ed email noreply solo per il repository, controllo che
  `CLAUDE.local.md` resti fuori, primo commit, repository pubblico con `gh repo create`, branch
  `sviluppo`.
- **Sessione 1b (server)**: Remote - SSH, chiave ed25519 dedicata, deploy key con scrittura,
  soprannome nel config di SSH, clone, configurazione del clone, `scp` di `CLAUDE.local.md`,
  Claude Code nella finestra remota. Una PR per togliere il glossario (finita su `main` invece
  che su `sviluppo`).
- **Decisione finale**: git e DevOps fuori dal focus. L'utente ha passato quasi tutta la sessione
  su git, ed era tempo tolto a Symfony e Angular. Da ora un branch solo, e git lo gestisce Claude.
- **Si riparte da**: sessione 2, Docker. Subito al sodo.
