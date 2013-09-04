The first step in using the authentication & authorization client is to add the following dependencies to your pom file:
```
<dependency>
    <groupId>org.openiot</groupId>
    <artifactId>security.client</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
<dependency>
    <groupId>org.apache.shiro</groupId>
    <artifactId>shiro-web</artifactId>
    <version>1.2.2</version>
</dependency>
<dependency>
    <groupId>org.pac4j</groupId>
    <artifactId>pac4j-oauth</artifactId>
    <version>1.4.1-SNAPSHOT</version>
</dependency>
<dependency>
    <groupId>io.buji</groupId>
    <artifactId>buji-pac4j</artifactId>
    <version>1.2.0-SNAPSHOT</version>
</dependency>
```
We use Apache Shiro [Apache Shiro][SHIRO] for authentication & authorization. [buji-pac4j][buji-pac4j] adds support for OAuth2.0 (using [pac4j][pac4j] library) authentication to Apache Shiro.






[SHIRO]: <http://shiro.apache.org/>
[buji-pac4j]: <https://github.com/bujiio/buji-pac4j>
[pac4j]: <https://github.com/leleuj/pac4j>