To install the Apix project, you will need to use a git service. After cloning the project and moving your computer, all you have to do is load dependencies that your apix has in your composer.

## Terminal Command For Installation

```bash
git clone https://github.com/aligurbuz/apix.git folderName
composer install
```

It is often helpful to have different configuration values based on the environment where the application is running. For example, you may wish to use a different cache driver locally than you do on your production server.

To make this a cinch, Apix utilizes the DotEnv PHP library by Vance Lucas. In a fresh Apix installation, the root directory of your application will contain a .env.example file.You should rename the file manually.

Your .env file should not be committed to your application's source control, since each developer / server using your application could require a different environment configuration. Furthermore, this would be a security risk in the event an intruder gain access to your source control repository, since any sensitive credentials would get exposed.

## For Linux 

```bash
cp .env.example .env
```
> You should rename the file (to .env from .env.example) manually for windows