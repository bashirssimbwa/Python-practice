# Dev_commands
Development Workflow commands and trouble shooting steps(Typscript  Applications)

**5/12/2026**

- Local startup failure , **npm run dev** failure because  Prisma client has not been generated

- **Error: Cannot find module '@app-name/prisma-client/client.js'**

- Every module still imports that folder as if it were an npm pacakage:

**The Fix:** 

- **Step 1: Install dependencies**
    - npm install

- **Step 2: Generate the client**
    - npx prisma generate 

- **Step 3: Sync the database only if generate succeeded**
    - npx prisma migrate dev
       - If the schema has not changed, Prisma prints; **Already in sync, no schema change or pending migration was found.
       **

- **step 4: Map the package name to the generated folder**
    - We add this code inside **compilerOptions** in the **tsconfig.json** file

"baseUrl": ".",

"paths": {
  "@app-name/prisma-client/client.js": ["./generated/prisma/client/client.js"],
  "@app-name/prisma-client/runtime/client": ["./generated/prisma/client/runtime/client.js"],
  "@app-name/prisma-client/*": ["./generated/prisma/client/*"]
}

- **Step 5: Start the app**   
  - npm run dev                    


- **Step 6:** We changed the **src/prisma/prisma-client.ts** 

-import { PrismaClient } from '../../generated/prisma/client';

export { Prisma } from '../../generated/prisma/client';

- **Step 7:** We perform a final pull from the main repo and repeat the process
  - git pull
  - npm install 
  - mpx prisma generate
  - npx prisma migrate dev
  - npm run dev 

- **Deleting Unnecessary Cache for storage(npm-cache)**; Stores  downloaded copies of Javascript packages to speed up future installs 
    - npm cache clean --force 

  - pip\cache

