Welcome to the Captcha wiki!


这个公共验证码仓库是想用来生成自己的验证码的时候搜集的。
```
server {
    listen 80;
    server_name demo.com;
    root    /www/htdocs/Captcha/demo/;
    index   index.php;
    error_log /usr/local/etc/nginx/logs/demo.error.log;
    access_log /usr/local/etc/nginx/logs/demo.access.log;

    location /
    {

    try_files $uri $uri/ /index.php?$args;

    }

    include /usr/local/etc/nginx/conf.d/php;
}
```