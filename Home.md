# Welcome to ExcelAnt !

## Team
- Amanel Gauriat
- Emmanuelle Wild
- Lionel Delamare
- Pierre Muller

# The project
## Structure

This project is build on a mono-repository architecture, as described in the scheme below.

```
project_root/
  |_ server/
  |  |_ src/
  |  |_ server.ts
  |
  |_ web-client
     |_ src/
```
The `server/` directory holds the API, and the `web-client/` directory holds the react application.

```
## Github rules

### Branches
- New branches should be created from branch "dev".
- There shall be three types of branches : feature (new developments) / fix (bug correction) / support
- Branches name should be written as: ex: {type}/{ticket-number}-{title}

### PR
- Everyone is assigned to review PR