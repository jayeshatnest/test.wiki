Download ERLANG 20.1	from http://www.erlang.org/downloads
Download RabbitMQ 3.6.14 from https://www.rabbitmq.com/install-windows.html
And install by following instructions.
Goto RabbitMQ installation directory - E:\installs\RabbitMQ\rabbitmq_server-3.6.14\sbin>
Execute below command to enable management console

rabbitmq-plugins enable rabbitmq_management

Restart RabbitMQ service

Open URL http://localhost:15672/

Login with crdentials : guest/guest