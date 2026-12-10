# call-me-maybe-preview

- `/` a `/demo/` – ukázka na vymyšlených datech (`cmm-showcase:`), beze změny.
- `/app/` – 10. 12. 2026 odstraněno: připojená zkušební kopie appky (skutečná data, klíče `cmm-candidate:`) už neběží.
  Je tam jen odkaz na https://tastybebe.github.io/call-me-maybe/, stránka smaže jen klíče `cmm-candidate:` a `app/sw.js`
  se sám odregistruje (nic nemaže z cache).

## Obnovení

Záloha je ve větvi `backup/pre-takedown-2026-12-10` a ve značce `pre-takedown-2026-12-10` (commit 1e1d1e7).
Obnova: `git checkout pre-takedown-2026-12-10 -- app` a commit + push do `main` (Pages se nasadí z větve `main`, kořen).
Nemazat zálohu, dokud ji Albert nepovolí.
