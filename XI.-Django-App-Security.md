[Read full article](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/web_application_security)

## Enforcing SSL/HTTPS
SSL/HTTPS can be enabled on the web server in order to encrypt all traffic between the site and browser, including authentication credentials that would otherwise be sent in plain text (enabling HTTPS is highly recommended). If HTTPS is enabled then Django provides a number of other protections you can use:

`SECURE_PROXY_SSL_HEADER` can be used to check whether content is secure, even if it is incoming from a non-HTTP proxy.

`SECURE_SSL_REDIRECT` is used to redirect all HTTP requests to HTTPS.

Use HTTP Strict Transport Security (HSTS). This is an HTTP header that informs a browser that all future connections to a particular site should always use HTTPS. Combined with redirecting HTTP requests to HTTPS, this setting ensures that HTTPS is always used after a successful connection has occurred. HSTS may either be configured with `SECURE_HSTS_SECONDS` and `SECURE_HSTS_INCLUDE_SUBDOMAINS` or on the Web server.

Use ‘secure’ cookies by setting `SESSION_COOKIE_SECURE` and `CSRF_COOKIE_SECURE` to True. This will ensure that cookies are only ever sent over HTTPS. Host header validation

Use `ALLOWED_HOSTS` to only accept requests from trusted hosts.There are many other protections, and caveats to the usage of the above mechanisms. While we hope that this has given you an overview of what Django offers, you should still read the Django security documentation.

### See also
[Security in Django](https://docs.djangoproject.com/en/2.0/topics/security/) (Django docs)

[Server side website security](https://developer.mozilla.org/en-US/docs/Web/Security) (MDN)

[Web security](https://developer.mozilla.org/en-US/docs/Web/Security) (MDN)

[Securing your site](https://developer.mozilla.org/en-US/docs/Web/Security/Securing_your_site) (MDN)

[Read full article](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/web_application_security)