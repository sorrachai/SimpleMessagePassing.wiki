Prerequisite: 
* have running AwsEc2 instances
* have working jar file and [configuration-file](https://github.com/sorrachai/SimpleMessagePassing/wiki/How-to-configure-Jgroup-to-discover-nodes-in-AWS). 
* have a working cluster-ssh for MacOS, see also [here](https://github.com/sorrachai/SimpleMessagePassing/wiki/How-to-run-cluster-ssh-on-MacOS).

Steps:
1. Prepare executable jar file, configuration file, and a setup script [aws-setup.sh](https://github.com/sorrachai/SimpleMessagePassing/blob/master/SimpleMessagePassing/scripts/aws-setup.sh) to upload to a public host.
2. Generate all instances ip-address 'hostlist.txt' by [aws-cli-command](https://gist.github.com/sorrachai/2b462440b7733961aabd4e8eba73ba11)
3. run  [cluster-ssh](https://github.com/sorrachai/SimpleMessagePassing/wiki/How-to-run-cluster-ssh-on-MacOS) for MacOS using 'hostlist.txt'
4. run the following set of commands via cluster-ssh: 
```
sudo wget -N http://YOUR.HOST.COM/aws-setup.sh
sudo chmod 777 aws-setup.sh
sed -i -e 's/\r$//' aws-setup.sh
./aws-setup.sh
```
5. Run jar file via cluster-ssh: 
```
java -jar -Xmx2048M -Xms400M  simpleMessagePassing.jar
```