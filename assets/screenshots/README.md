# Screenshots

This is where I drop my screenshots. The doc pages already point at these exact file
names, so once I save an image at the path below it just shows up, I don't have to
touch the markdown.

There are two kinds of screenshots I use in the docs:

- **Running**: the program actually running (terminal output, Postman responses, a
  browser page, a console UI).
- **Code**: a shot of code or a file in my editor, for the spots where seeing it
  laid out helps more than the output.

## exercise-go/, all done ✅

| File name | Type | What I'm capturing |
|-----------|------|--------------------|
| `main-menu.png` | running | The main difficulty menu on launch |
| `menu-navigation.png` | running | Going from the main menu into a tier sub-menu |
| `easy-menu.png` | running | The Easy exercises menu |
| `easy-oddeven.png` | running | The Even/Odd exercise running |
| `easy-calculator.png` | running | The simple calculator running |
| `medium-menu.png` | running | The Medium exercises menu |
| `medium-atm.png` | running | The ATM exercise running |
| `medium-guess.png` | running | The guessing game running |
| `medium-diamond.png` | running | The diamond pattern output |
| `hard-menu.png` | running | The Hard exercises menu |
| `hard-arrays.png` | running | The Arrays & Slices sub-menu running |
| `hard-strings.png` | running | The Strings sub-menu running |
| `hard-maps.png` | running | The Maps sub-menu running |
| `hard-structs.png` | running | The Structs sub-menu running |
| `docker-run.png` | running | The CLI running inside Docker |

## moody/, all done ✅

| File name | Type | What I'm capturing |
|-----------|------|--------------------|
| `go-run-example.png` | running | `go run printing.go` output: also used as the printing.go format-verb shot |
| `loops-output.png` | running | loops.go output |
| `maps-output.png` | running | maps.go output |
| `recursion-output.png` | running | recursion.go output |
| `passbyvalue-output.png` | running | passbyvalue.go output |
| `stdlib-output.png` | running | standardLibrary.go output |
| `bill-stage1.png` | running | The structsandcustom bill output |
| `bill-save-file.png` | code | A saved bill `.txt` file opened up |

## expense-splitter/, all done ✅

| File name | Type | What I'm capturing |
|-----------|------|--------------------|
| `stack-up.png` | running | `docker compose ps` with all five services up |
| `health-check.png` | running | `curl http://localhost:8080/health` returning ok |
| `make-help.png` | running | `make help` listing all targets |
| `sqlc-generate.png` | code | `make sqlc` running + the generated repo files in the editor |
| `keycloak-admin-console.png` | running | The expense-splitter realm in the Keycloak admin console |
| `keycloak-login-theme.png` | running | The custom-branded Keycloak login page (English) |
| `keycloak-login-ar.png` | running | The same login with `?ui_locales=ar` (Arabic, RTL) |
| `me-endpoint.png` | running | Fetching a token (`make kc-token`) and calling `/me` |
| `postman-collection.png` | running | The collection folders in Postman |
| `postman-login.png` | running | The Login request storing the access token |
| `postman-create-group.png` | running | Creating a group + the response with tokens |
| `group-summary.png` | running | The `/groups/:id/summary` response |
| `settlement-plan.png` | running | `/groups/:id/settlement` with "N of M settled" |
| `settlement-tests.png` | running | `make test-pkg RUN='TestFairShares\|TestComputePlan'` output |
| `tamper-tests.png` | running | The tamper suite run (`RUN='TestTamper'`) |

> If I want a screenshot the docs don't list yet, I add it here and drop a matching
> `![caption](../assets/screenshots/<folder>/<file>.png)` line into the page. For a
> code shot I just say so in the caption.
