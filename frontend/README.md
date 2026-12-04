# Frontend

## Requirements

Install Node.js **26.13.0** and npm **11.20.0**. Run the commands from the repository root. Use `npm` on Linux.

## Run with live reload

Start the [Compose stack](../README.md#start), then run these commands.

```powershell
npm.cmd --prefix frontend ci
npm.cmd --prefix frontend start
```

Open [localhost:4200](http://localhost:4200/). The dev server forwards `/api` to the stack on port 8081. If you change `FRONTEND_PORT`, update the port in [proxy.conf.json](proxy.conf.json).

## Test and build

```powershell
npm.cmd --prefix frontend test
npm.cmd --prefix frontend run build
```

Add unit tests next to the code they cover. See [home.spec.ts](src/app/home.spec.ts). The production build goes to `frontend/dist/app/browser/`.
