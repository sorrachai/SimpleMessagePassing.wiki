Prerequisites:
1. Have running AWS instances with java installed.

Summary: use JDBC_PING along with free mySQL database website (e.g., GearHost); also need to specify public/private ip address at run time on each instance. 

Steps:
1. Set up mySQL database. The standard recommendation is to use AWS RDS. For absolutely free website (at least I do not need to upgrade service), I use GearHost. GeatHost is pretty much self-contained. They have great documentation and walk-through guide. You can sign up and create an empty database there. We will use 'YOUR_DATABASE_SERVER_URL', 'YOUR_DATABASE_USERNAME', 'YOUR_DATABASE_PASSWORD' in later steps.  
2. Set up connection driver. I use "com.mysql.jdbc.Driver". Download 'com.mysql.jdbc_5.1.5.jar' (you may search for it) to add to java classpath. 
3. Configure JDBC_PING (Consult https://developer.jboss.org/wiki/JDBCPING for more detail). Add the following configuration in your Jgroup configuration file: https://gist.github.com/sorrachai/94081629359e6d62d7f059673a8f7bd8 . Also, use TCP connection. 
4. We need to use public and private ip address at each AWS instance. It is more convenient to set at run time on each instance. At application code, add the followings in main method: 
https://gist.github.com/sorrachai/229a0dfa2c46f95c046f88d5e1ce06fb. 
5. We are done. To test, you can try modifying the simpleChat tutorial accordingly and compile into jar file using Eclipse. Go ahead and upload to AWS instance. Supply -bind_addr "YOUR_AWS_PRIVATE_IP" -external_addr "YOUR_AWS_PUBLIC_IP" when run java -jar command. 

Final note: here is my working jgroup configuration file: https://gist.github.com/sorrachai/b65738008ae16445d6a73a06f9a184e0 Feel free to reuse it. 
 

