# Encryption Extra Credit
As per the extra credit listed in the problem statement of iTrust2, we configured our server to use encryption for increased data security.
## Configuration
To set up data encryption on your server (Windows only):
1. First run the following command from the command prompt, where %JAVA_HOME% is the location of Java on your machine:
   `"%JAVA_HOME%\bin\keytool" -genkey -alias tomcat -keyalg RSA`
2. You will be prompted to enter information about your organization, as well as several passwords. The organizational information is irrelevant, enter anything. For all passwords, just enter a password of "password".
3. Next, in project explorer, expand "Servers", expand "Tomcat v9 Server at localhost-config", and open server.xml.
4. Insert the following XML snippet anywhere inside of the Service XML tag, replacing [currentuser] with the username of the current user in the Windows system:
    `<Connector SSLEnabled="true" acceptCount="100" clientAuth="false"
    disableUploadTimeout="true" enableLookups="false" maxThreads="25"
    port="8443" keystoreFile="C:\Users\[currentuser]\.keystore" keystorePass="password"
    protocol="org.apache.coyote.http11.Http11NioProtocol" scheme="https"
    secure="true" sslProtocol="TLS" />`
5. Save the XML and restart the server and you should be good to go.
6. (Optional) If you want to ensure that your application can ONLY be accessed via a secured connection (note that this will interfere with the confirmation section below), add the following XML snippet to web.xml (same location as server.xml) anywhere before the web-app tag ends:
    `<security-constraint>
	    <web-resource-collection>
	        <web-resource-name>securedapp</web-resource-name>
	        <url-pattern>/*</url-pattern>
	    </web-resource-collection>
	    <user-data-constraint>
	        <transport-guarantee>CONFIDENTIAL</transport-guarantee>
	    </user-data-constraint>
	</security-constraint>`
Now, simply navigate to https://localhost:8443/iTrust2. Note that your connection will be deemed unsafe by the browser. This is because the certificate is not signed.
## Confirmation
There are many, many ways to check that your data is encrypted, but I found it most helpful to compare the unencrypted and encrypted packets using Wireshark and npcap:
1. Download [Wireshark](https://www.wireshark.org/download.html) and [npcap](https://nmap.org/npcap/).
2. Open Wireshark and select Npcap Loopback Adapter (this is necessary to capture traffic to localhost).
3. Start iTrust server in Eclipse.
4. Open up Chrome, navigate to [iTrust2 (unsecured)](http://localhost:8080/iTrust2). Note that if you chose to set your application to only be accessible via secured connection, you won't be able to execute this step.
5. Switch back to Wireshark and click the blue fin in the top left corner to begin capturing network traffic.
6. Switch back to iTrust2 home page and log in. Additionally, you can interact with the application to generate additional network traffic.
7. Switch back to Wireshark and click the red square in the top left corner to stop capturing.
8. You should now be able to view all the packets from that set of requests. Find the login request and click it. If you look through the data from the request, you should be able to see the plain text username and password.
9. Repeat steps 4-7 while navigating to the https port, [iTrust2 (secured)](https://localhost:8443/iTrust2)
10. When looking through the network traffic, you will see that there is no login web request, and the data is encrypted for every request.