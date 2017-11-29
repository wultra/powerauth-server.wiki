In order to function correctly, PowerAuth 2.0 software requires Bouncy Castle to be available. While some servers, such as Wildfly, already come with own BC version, other servers, for example Tomcat, requires BC to be installed system-wide.

Installation of Bouncy Castle is done in two steps:

* Add the Bouncy Castle provider jar to the $JAVA_HOME/jre/lib/ext directory
* Create a Bouncy Castle provider entry in the $JAVA_HOME/jre/lib/security/java.security file

The entry to java.security will look something like the following:

`security.provider.N=org.bouncycastle.jce.provider.BouncyCastleProvider`

Replace N with the order of precedence you would like to give Bouncy Castle in comparison to the other providers in the file. Recommended would be the last entry in the list - N being the highest number in the list.

_Warning: Configuring Bouncy Castle as the first provider (security.provider.1) may cause JVM errors._

You can get the Bouncy Castle provider here:
https://mvnrepository.com/artifact/org.bouncycastle/bcprov-jdk15on