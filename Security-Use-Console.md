The Security&Privacy modules comes with a management console which provides the following functionality:
- Defining/managing permissions for registered services
- Defining/managing roles for registered services
- Assigning roles to users or revoking roles from users

For using the management console _security-server_ module must be deployed. Instructions for deploying the security-server module are [here](Security-Use-Server/). This web application is registered in OpenIoT CAS by the name of _openiot-security-manager-app_.

You can deploy the security console web application by running `mvn jboss-as:deploy` in _security-management_ module. After successful deployment go to [http://localhost:8080/security.management/](http://localhost:8080/security.management/) for using security module management console. Log in with username __admin__, and password __secret__. This user has all the necessary permissions to manage users and permissions for all registered services.

For using the security-management application, users need to have a permission called `admin:user_mgmt_general`. This means that without this permission the user doesn't have access to the functionality of the security management application. The list of other service-specific permissions is provided in the table below.


For example, if you want to grant all permissions to user _openiotuser_ to manage roles and permissions for service _openiot-security-manager-app_, you can create a role _user-manager_ in service _openiot-security-manager-app_ and add the above permissions to this role. Then assign this role to _openiotuser_. Note that __SERVICE_NAME__ in the above permissions must be replaced by _openiot-security-manager-app_.