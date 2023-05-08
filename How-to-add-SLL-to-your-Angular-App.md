# Installing mkcert
mkcert is compatible with Windows, Linux and macOS, and in this case, I will install mkcert on Windows.

Before that, you must install [Chocolatey](https://chocolatey.org/) . I won't show you how to install [Chocolatey](https://chocolatey.org/) as you can find the full Chocolatey installation guide from [here](https://chocolatey.org/install) .

Then you can install mkcert using:

```bash
choco install mkcert
```

# Creating a local trusted CA
We should now create a trusted certificate authority in the root store of our system using the following command.

```bash
mkcert -install
```

This will create a local certificate authority (CA) that only your device trusts. Running the mkcert -CAROOT command will give you the path to the local CA certificate.

# Generating an SSL certificate
You can now generate an SSL certificate. To do so, navigate to the location where you need to generate the SSL certificate and run the following command.

```bash
mkcert localhost
```

The above command will generate a certificate and private key for your domain. You can replace localhost with a domain name of your choice.

Note: The only purpose of using mkcert is to use it in development, not in production!
Great! We have completed the configuration of mkcert. Pretty simple, right? Now let's see how we can integrate these certificates to the frontend of our application.

# Configuring SSL for the frontend
Since most JavaScript developers use Angular and React as their frontend frameworks these days, I will show how to integrate SSL for Angular and React projects.

Angular
To host an Angular development server locally with HTTPS, we should use the --ssl, --ssl-keyand --ssl-cert options along with ng serve. For a smooth implementation, we could change the start script in package.json as follows and run npm start.

```typescript
"scripts": { 
  { "start": 
   "ng serve --ssl true --ssl-key {KEY-PATH} --ssl-cert {CERT-PATH}" 
}
```

Replace {KEY_PATH} and {CERT-PATH} with the paths to the locations of your generated private key and certificate, respectively.