The back-jo-project is an API to connect the web application 'Billetterie Officielle des Jeux Olympiques' with the MySQL database.

This API use nestJs 10 (for know prerequisites go to README.md).

This API handle data like events, offers, orders and tickets. Allows to Create, Read, Update and Delete data.

# Architectural

## The route of an HTTP request:

!image
Request receive from front -> main.ts -> module -> guards -> controller -> service -> back to the front

Note:
* The services communicate with database with TypeOrm queries which use entities and repository.

## The guards
There are 2 guards: The auth-guard validate the token and refuse access if it is expired; the role-guard check if the user is an administrator and if he is allow to make action.


# Security

* TypeOrm prevent SQL injection because the framework treat the value as prepared statements
* In entities, constraints exists like on delete set null and avoid to delete data accidentally
* Implementation of bcrypt to hash password before save in database with saltround of 10,
* Implementation of JWT to provide an access token at the login and check the validity when it is necessary, the token expire in 3h,
* Implementation of separation of duties and rights with guards,
* DTO use class-validator to check the type of the data received,
* Implementation of ParseFilePipe to check the type and the size of the uploaded files.
  

# Deployment

* This API is deploy on EC2 instance on AWS. After launch instance, I install node and git. I clone my repository github. In folder, I install npm. After, I run the commande : npm run build to build the API.
* To start server even if the terminal is closed, I use PM2 and run the command : pm2 start dist/main.js
* The API use Secret Manager to retrieve all environment variable.
* If any error, check the security group or AMI role.

# Futur developments

* Currently the mail is send with the sandbox of mailtrap, implementation of real SMTP is expected.
* Development of more unit test,
* Implementation of swagger,
* Implementation of CORS and CSP for more security,
* Implementation of Caddy or second origin in Cloudfront for HTTPS connection.
