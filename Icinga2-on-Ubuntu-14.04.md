### Icinga2 on Docker on ubuntu 14.04 and with classic GUI


`git clone git@github.com:maradwan/docker_icinga2.git 

docker build -t icinga2/master .

docker run -h icinga.master -d -p 10022:22 -p 8080:80 icinga2/master

To access to Icinga2 classic by http://localhost:8080/icinga2-classicui/  `

Username name : icingaadmin
password is : password