[English](Contributing) · **Deutsch**

# Mitmachen

Arbeit an der Library selbst (dieses Repo):

```bash
npm install
npm test        # Jest
npm run lint    # Prettier-Prüfung
```

Das Paket hat keinen Build-Schritt. Änderungen in einem Projekt testen, das das Paket nutzt, z. B. mit `npx srl init test-project` aus diesem Repo angelegt oder über `npm link`. `test-project/` und `test-data/` sind per `.gitignore` ausgeschlossene Arbeitsordner.

## Git-Workflow

- Von `main` als `feature/*` abzweigen.
- Mergen und Releases übernehmen die Maintainer.

## Releases

Ein GitHub-Release (Tag `X.Y.Z`, ohne Präfix `v`) startet den Workflow `npm-publish`. Er schreibt die Version in `package.json`, erzeugt `scripts/**/*.d.ts` neu und veröffentlicht auf npm.
