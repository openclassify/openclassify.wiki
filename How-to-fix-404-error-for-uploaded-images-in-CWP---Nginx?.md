Web server settings -> WebServers Vhost Template Editor -> Check fpm laravel conf for Nginx


Delete these lines for both http and SSL

`
location ~.*.(%proxy_extensions%)$ {`
            `expires max;`
`}
`