# Encryption Extra Credit
As per the extra credit listed in the problem statement of iTrust2, we configured our server to use encryption for increased data security.
## Configuration
To set up data encryption on your server (Windows only):
1. First run the following command from the command prompt, where %JAVA_HOME% is the location of Java on your machine:
   `"%JAVA_HOME%\bin\keytool" -genkey -alias tomcat -keyalg RSA`
2. You will be prompted to enter information about your organization, as well as several passwords. The organizational information is irrelevant, enter anything. For all passwords, just enter a password of "password".
2. Next, in project explorer, expand "Servers", expand "Tomcat v9 Server at localhost-config", and open server.xml.
3. Insert the following XML snippet anywhere inside of the Service XML tag, replacing [currentuser] with the username of the current user in the Windows system:
    `<Connector SSLEnabled="true" acceptCount="100" clientAuth="false"
    disableUploadTimeout="true" enableLookups="false" maxThreads="25"
    port="8443" keystoreFile="C:\Users\[currentuser]\.keystore" keystorePass="password"
    protocol="org.apache.coyote.http11.Http11NioProtocol" scheme="https"
    secure="true" sslProtocol="TLS" />`
## Confirmation
4. Save the XML and restart the server and you should be good to go.
5. (Optional) If you want to ensure that your application can ONLY be accessed via a secured connection, add the following XML snippet to web.xml (same location as server.xml) anywhere before the web-app tag ends:
    `<security-constraint>
	    <web-resource-collection>
	        <web-resource-name>securedapp</web-resource-name>
	        <url-pattern>/*</url-pattern>
	    </web-resource-collection>
	    <user-data-constraint>
	        <transport-guarantee>CONFIDENTIAL</transport-guarantee>
	    </user-data-constraint>
	</security-constraint>`