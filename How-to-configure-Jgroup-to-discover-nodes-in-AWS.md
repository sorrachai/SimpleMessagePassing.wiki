Prerequisites:
1. Have running AWS instances with java installed. 
2. For each instance, set security group to open to incoming tcp connection. If you are not sure, you can set open to the world for this purpose, e.g., all traffic, all port, all range. Later, you can set appropriate inbound security group rules.
  
Summary: use JDBC_PING along with free mySQL database website (e.g., GearHost); also need to specify public/private ip address in tcp for each instance. 

Steps:
1. Set up mySQL database. The standard recommendation is to use AWS RDS. For absolutely free website (at least I do not need to upgrade service), I use GearHost. GeatHost is pretty much self-contained. They have great documentation and walk-through guide. You can sign up and create an empty database there. We will use 'YOUR_DATABASE_SERVER_URL', 'YOUR_DATABASE_USERNAME', 'YOUR_DATABASE_PASSWORD' in later steps.  
2. Set up connection driver. I use "com.mysql.jdbc.Driver". Download 'com.mysql.jdbc_5.1.5.jar' (you may search for it) to add to java classpath. If you use Eclipse, you can compile it into jar file. 
3. Configure JDBC_PING (Consult https://developer.jboss.org/wiki/JDBCPING for more detail). Add the following configuration in your Jgroup configuration file: https://gist.github.com/sorrachai/94081629359e6d62d7f059673a8f7bd8 
4. Configure TCP. Add bind_addr=AWS_PRIVATE_ADDRESS, and external_addr=AWS_PUBLIC_ADDRESS as follows: https://gist.github.com/sorrachai/cd43fb5f8c3ce0bb97d908d2aafe24f5

Final note: here is my working jgroup configuration file: https://gist.github.com/sorrachai/b65738008ae16445d6a73a06f9a184e0 Feel free to reuse it.  Tested with Java 8. 
 

