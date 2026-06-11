# smr_exam_corrections

Correcciones del proyecto de Angel

1- el -y en los apt upgrade 
2- quitar del compose el volumen de var-log-named
3- borrar dicha carpeta del proyecto entero
4- añadir los includes en el named.conf
5- hacer un entrypoint con el siguiente contenido


#!/bin/bash
mkdir -p /var/log/named
chown -R bind:bind /var/log/named
chmod 750 /var/log/named
touch /var/log/named/named.log
chown bind:bind /var/log/named/named.log
ip addr flush dev eth0
dhclient -v eth0
service named start
sleep infinity

6- incluir en el named.conf tanto named.conf.acl como named.conf.logging

6.1- contenido de dichos archivos

named.conf.logging

logging {
    channel default_log {
        file "/var/log/named/named.log" versions 3 size 5m;
        severity debug 3;
        print-time yes;
        print-severity yes;
        print-category yes;
    };

    category default { default_log; };
    category queries { default_log; };
    category security { default_log; };
    category update { default_log; };
    category resolver { default_log; };
};


named.conf.acl

acl "secondary-dns" {
    172.22.18.3;
};

AÑADIDO DE BOUET

En el .yaml se ha añadido un gateway falso para que docker no asigne la .1 a un contenedor fantasma
Tambien en el yaml las mac se han cambiado a estar debajo de networks: en cada contenedor para que 
dhcp pueda provisionar ip
# smr_exam_corrections
# smr_exam_corrections
