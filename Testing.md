## Setup

1. Install Node modules

        $ npm install

2. Change environment and seed database

        $ export NODE_ENV=test && npm init -f && npm run db-init

3. Start scheduler and server

        $ export OMS_SCHEDULER="true" && node --inspect server.js

## Execution

1. With server running, open additional terminal instance

2. Run test suite

        $ npm test