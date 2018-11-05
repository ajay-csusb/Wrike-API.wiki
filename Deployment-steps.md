Deployment steps

`cd ~/Wrike-API`.

Always check which branch you are on. By default its dev when switching to production it should be set to master.

Run `npm update`.

Get all existing node processes by running `ps -ax | grep node`

The output may contain such statements.
```
26700 ? Ssl 0:00 /usr/local/bin/node /usr/lib/node_modules/forever/bin/monitor app.js
26706 ? Sl 0:01 /usr/local/bin/node /home/administrator/Wrike-API/app.js
```

Kill all existing node processes.
```
kill -9 26700
kill -9 26706
```

- Run `nodemon app.js`

Important commands used for debugging
`netstat -l`

Install PM2 if not already installed.
`npm install pm2 -g`

Run PM2 using
`pm2 start app.js`

In an event of new deployment run
`pm2 restart app`
