:
  - name: obeida-db
    plan: free
    databaseName: obeida
    user: obeida

services:
  - type: web
    name: obeida-supermarket
    runtime: python
    plan: free
    buildCommand: unzip -o OBEIDA_SUPERMARKET_RENDER_READY.zip -d app && cd app && chmod +x build.sh && ./build.sh
    startCommand: cd app && python manage.py ensure_admin && gunicorn config.wsgi:application --bind 0.0.0.0:$PORT --workers 1 --timeout 120
    healthCheckPath: /
    envVars:
      - key: DATABASE_URL
        fromDatabase:
          name: obeida-db
          property: connectionString
      - key: DJANGO_SECRET_KEY
        generateValue: true
      - key: DEBUG
        value: "0"
      - key: ALLOWED_HOSTS
        value: ".onrender.com,localhost,127.0.0.1"
      - key: CSRF_TRUSTED_ORIGINS
        value: "https://*.onrender.com"
      - key: OBEIDA_ADMIN_USERNAME
        sync: false
      - key: OBEIDA_ADMIN_EMAIL
        sync: false
      - key: OBEIDA_ADMIN_PASSWORD
        sync: false
