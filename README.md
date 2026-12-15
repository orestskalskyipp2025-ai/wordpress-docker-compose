# WordPress у Docker Compose
Розгортання WordPress (MySQL + PHP-FPM + Nginx з SSL).

## Запуск
1. Додати в /etc/hosts: 127.0.0.1 wordpress-student.local
2. Згенерувати сертифікат у nginx-conf/:
   openssl genrsa -out wordpress-student.key 2048
   openssl req -new -x509 -key wordpress-student.key -out wordpress-student.crt -days 365
3. cp .env.example .env і задати паролі
4. docker compose up -d
5. Відкрити https://wordpress-student.local
