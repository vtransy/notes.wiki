# multi store
map $http_host $MAGE_RUN_CODE {
   cpw.local th;
}

map $http_host $MAGE_RUN_TYPE {
    cpw.local store;
}

server {
     listen 80;
     server_name cpw.local;
     #server_name 10.0.0.51;
     set $MAGE_ROOT /var/www/html/cpw;
     include /var/www/html/cpw/nginx.conf.sample;
     error_log /var/www/html/logs/cpw.error.log;
}

#============================================