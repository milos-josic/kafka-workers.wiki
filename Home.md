Welcome to the kafka-workers wiki!

## Running project

Step 1:
** npm run build**
This will run the build script defined in package.json file which at the present moment is "build": "tsc --build".
This command will transform all the typescript files into JavaScript ones and copy them in 'out' folder, specified in tsconfig.json file.

Step 2:

In order to start both scheduler and two instances of worker process you need to use PM2 start ecosystem.config.js

![pm2 process manager](https://user-images.githubusercontent.com/5521914/68791071-d9389f00-0648-11ea-9e6f-c287147c3df3.png)