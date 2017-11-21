#Encryption Extra Credit
As per the extra credit listed in the problem statement of iTrust2, we configured our server to use encryption for increased data security.
To set up data encryption on your server (Windows only):
1. First run the following command from the command prompt, where %JAVA_HOME% is the location of Java on your machine:
   `"%JAVA_HOME%\bin\keytool" -genkey -alias tomcat -keyalg RSA`
2. Next, in project explorer, expand "Servers", expand "Tomcat v9 Server at localhost-config", and open server.xml.
3. Insert the following xml snippet into the xml somewhere between <Service name="Catalina"> and </Service>:
    `<Connector SSLEnabled="true" acceptCount="100" clientAuth="false"
    disableUploadTimeout="true" enableLookups="false" maxThreads="25"
    port="8443" keystoreFile="C:\Users\WillGlas\.keystore" keystorePass="password"
    protocol="org.apache.coyote.http11.Http11NioProtocol" scheme="https"
    secure="true" sslProtocol="TLS" />`