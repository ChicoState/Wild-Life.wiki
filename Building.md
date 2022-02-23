This guide assumes you are on a unix system.

# Go

The go project is located in the root directory of the repository.

### Development
If you only intend to run the program on your local machine, you can use go's run command.

```
~ go run main.go
```

### Staging
For production hosting, it is recommended to build then run the compiled binary.

```
~ go build main.go
~ ./main
```

# Vue

The Vue project is located in the subdirectory `client` directory of the repository.

### Development
Vite provides a live editing interface for Vue 3, it can be accessed by running the 'dev' command defined in `client/package.json`.

```
# Move to client directory if not already
~ cd client

# Yarn
~ yarn run dev

# NPM
~ npm run dev
```

### Staging
Before deploying a Vue3/Vite project, you must first build in order to compress and optimize the website.

```
# Move to client directory if not already
~ cd client

# Yarn
~ yarn build
~ yarn run serve

# NPM
~ npm build
~ npm run serve
```


