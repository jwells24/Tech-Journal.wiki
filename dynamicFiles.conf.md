module(load="imudp") <br>
input(type="imudp" port="514" ruleset="RemoteDevice") <br>
template(name="DynFile" type="string" <br>
	string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"<br>
)<br>
ruleset(name="RemoteDevice"){<br>
	action(type="omfile" dynaFile="DynFile")<br>
}