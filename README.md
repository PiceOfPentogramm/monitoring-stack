# monitoring-stack

**Описание:** Docker Compose стек для мониторинга с Prometheus, Grafana, Nginx и nginx-exporter.

**Структура:**
- `docker-compose.yml` — оркестрация контейнеров
- `prometheus/prometheus.yml` — конфиг Prometheus (job'ы для сбора метрик)
- `nginx/nginx.conf` — конфиг Nginx (проксирование на Grafana, выставление /nginx_status)
- `.env` — переменные окружения (пароль Grafana)

**Как работает:**
1. Prometheus собирает метрики с трёх sources: себя, Grafana, Nginx (через nginx-exporter)
2. nginx-exporter читает /nginx_status от Nginx и переводит в Prometheus формат
3. Grafana подключается к Prometheus и отображает метрики

**Для запуска:**
```bash
docker-compose up
```
- Prometheus: localhost:9090
- Grafana: localhost:3000 (admin / пароль из .env)
- Nginx: localhost:80