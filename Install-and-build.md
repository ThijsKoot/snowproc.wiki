## Install
Install: 
```
npm install snowproc
```

Scaffold a new project:
```
npx snowproc-new
```

## Build
```
npx snowproc-compile
```

The compilation process is as follows:
1. SnowProc looks for classes that inherit from Procedure and Arguments
2. Generate additional code for running in Snowflake
3. Concatenate all code including SnowProc libraries into a single file
4. Invoke Typescript-compiler to transpile to plain JavaScript
5. Add surrounding SQL-statement based on procedure and its properties