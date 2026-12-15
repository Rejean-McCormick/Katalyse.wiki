# Getting started

> **v0.3.0 architecture update:** Keen Konnect is the stable canonical core. Katalyse consumes project context, performs iterative specialized work, and prepares structured, traceable return candidates for Konstruct, Stockage and Kompendio. No structural refactoring. See [Knowledge Return Loop](Knowledge-Return-Loop). Older v0.2 implementation details remain historical baseline.

The v0.3.0 development build retains the v0.2 local baseline and runs locally with SQLite and synthetic demo principals. It is not a production deployment. Do not use confidential research, participant data, production secrets or hazardous equipment.

## Windows

Python 3.11+ (3.12 recommended), from the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[test]"
$env:KATALYSE_DATABASE_URL = 'sqlite:///./katalyse-v02.db'
.\scripts\start-demo.ps1
```

## Linux and macOS

```sh
python -m venv .venv
. .venv/bin/activate
pip install -e '.[test]'
export KATALYSE_DATABASE_URL=sqlite:///./katalyse-v02.db
sh scripts/start-demo.sh
```

Open http://127.0.0.1:8000. Use the generated researcher or reviewer token displayed in the terminal. Create a demo workspace, select a Studio, choose a tool, load its sample input, submit the job and refresh its history. The native aggregate editor is below the specialized tools.

Use a new database filename for an older greenfield build. The current build does not migrate previous databases. The delivered archive contains no database or secrets.

## API and optional React UI

The interactive API documentation is at http://127.0.0.1:8000/api/docs. The default client does not need a frontend build. An optional React/TypeScript client is provided under `frontend/react`:

```sh
cd frontend/react
npm install
npm run build
```

Restart the server and open http://127.0.0.1:8000/workbench/ after a successful build. This client has not been compiled or browser-qualified in the recorded release validation. The French selector covers selected controls only.

## Next steps

Read [Tools and Execution](Tools-and-Execution), [API Reference](API-Reference) and [Security and Governance](Security-and-Governance). For Docker, configuration and recovery see [Operations](Operations).

## Owner-connected development demonstration

For the qualified FakePlant project path, start the authorized local Konnaxion services and use the project-7 workspace owner flow rather than a generic demo token as remote authorization. See [FakePlant Development Integration](FakePlant-Development-Integration) for the explicit review/return/feedback sequence. The default no-build UI has a Facet source adoption; see [Facet Interface](Facet-Interface). The optional React client and complete multilingual support remain outside this qualification.
