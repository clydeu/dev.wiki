upstream webapp{
    server localhost:8080;
}

upstream resume{
    server localhost:8081;
}

upstream service {
    server localhost:8082;
}

server {
    server_name bordline.cf www.bordline.cf;
    location / {
        proxy_pass http://webapp/;
    }
    location /resume{
        proxy_pass http://resume/;
    }
    location /service {
        proxy_pass http://service/;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/evolve.zepben.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/evolve.zepben.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot


}


server {
    if ($host = www.bordline.cf) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    if ($host = bordline.cf)) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80;
    server_name bordline.cf www.bordline.cf;
    return 404; # managed by Certbot

}