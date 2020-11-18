# Getting Started to Contribute
There are a few different ways to run this application but the recommended way is to run it with [Docker](https://docker.com). The following setup follows getting running with Docker.

**Requirements**
- [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop) / [Docker Engine for Linux](https://docs.docker.com/engine/install/#supported-platforms)
- Create a Spotify app through their [developer portal](https://developer.spotify.com/dashboard/)
- [NodeJS](https://nodejs.org/en/)

**Setting up Spotify developer app**
1. Go to [Spotify Developer Dashboard](https://developer.spotify.com/dashboard/login) and login.
2. Click 'Create an App' and fill out the information.
3. Copy down the Client Id and Client Secret to put into the apps configuration file.
> IMPORTANT: Your client secret is the password to your Spotify application. Do not commit it to source or share it publically. It is recommended to use a [secret manager](https://docs.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-5.0&tabs=windows)
4. Click on Edit Settings in the top right corner.
5. Go to Redirect URIs and enter `https://localhost:44346/account/authorized`

**Setting up application**
1. Fork and clone repository locally
2. Go to [appsettings.json](https://github.com/hibroseph/SpotSync/blob/master/SpotSync/appsettings.json) in SpotSync web application and add your client id and client secret into the configuration file. 
> IMPORTANT: Your client secret is the password to your Spotify application. Do not commit it to source or share it publically. It is recommended to use a [secret manager](https://docs.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-5.0&tabs=windows)
3. Run `npm run build` to produce a javascript file from typescript
4. Go to the root level of the application and run `docker-compose up`
5. Your application should be running at `https://localhost:44346/`