# 모니터링 yml & 도커컴포즈

1. prometheus.yml
    
    ```yaml
    global:
      scrape_interval: 15s
      evaluation_interval: 15s
    
    scrape_configs:
    #  - job_name: 'redis_exporter_targets'
    #    static_configs:
    #      - targets:
    #          - redis://shared-redis:6379
    #          - redis://queue-redis:6379
    #    metrics_path: /scrape
    #    relabel_configs:
    #      - source_labels: [ __address__ ]
    #        target_label: __param_target
    #      - source_labels: [ __param_target ]
    #        target_label: instance
    #      - target_label: __address__
    #        replacement: redis-exporter:9121
    
    #  - job_name: 'redis-exporter'
    #    static_configs:
    #      - targets: ['redis-exporter:9121']
    
      - job_name: 'redis-exporter-shared'
        static_configs:
          - targets: ['redis-exporter-shared:9121']
    
      - job_name: 'redis-exporter-queue'
        static_configs:
          - targets: ['redis-exporter-queue:9121']
    
      - job_name: 'prometheus'
        static_configs:
          - targets: ['localhost:9090']
    
      - job_name: 'eureka-server'
        metrics_path: '/actuator/prometheus'
        static_configs:
          - targets: ['host.docker.internal:19000']
    
      - job_name: 'gateway'
        metrics_path: '/actuator/prometheus'
        static_configs:
          - targets: ['host.docker.internal:19005']
    
      - job_name: 'auth-service'
        metrics_path: '/actuator/prometheus'
        static_configs:
          - targets: ['host.docker.internal:19010']
    
      - job_name: 'restaurant-service'
        metrics_path: '/actuator/prometheus'
        static_configs:
          - targets: ['host.docker.internal:19020']
    
      - job_name: 'queue-service'
        metrics_path: '/actuator/prometheus'
        static_configs:
          - targets: ['host.docker.internal:19030']
    
      - job_name: 'reservation-service'
        metrics_path: '/actuator/prometheus'
        static_configs:
          - targets: ['host.docker.internal:19040']
    
      - job_name: 'notification-service'
        metrics_path: '/actuator/prometheus'
        static_configs:
          - targets: ['host.docker.internal:19050']
    
      - job_name: 'payment-service'
        metrics_path: '/actuator/prometheus'
        static_configs:
          - targets: ['host.docker.internal:19060']
    
    ```
    
2. 도커로 그라파나, 프로메테우스, redis-exporter 실행
    
    ```yaml
      # Queue 서비스 전용 Redis
      queue-redis:
        image: redis:latest
        container_name: queue-redis
        ports:
          - "6380:6379"
    
      # 공유 Redis
      shared-redis:
        image: redis:latest
        container_name: shared-redis
        ports:
          - "6379:6379"
    
      grafana:
        image: grafana/grafana
        ports:
          - "3000:3000"
        depends_on:
          - prometheus
    
      prometheus:
        image: prom/prometheus
        ports:
          - "9090:9090"
        command:
          - '--config.file=/etc/prometheus/prometheus.yml'
        volumes:
          - ./prometheus.yml:/etc/prometheus/prometheus.yml
    
      # Redis Exporter for Shared Redis
      redis-exporter-shared:
        image: oliver006/redis_exporter
        container_name: redis-exporter-shared
        ports:
          - "9121:9121"
        environment:
          REDIS_ADDR: "shared-redis:6379"
        depends_on:
          - shared-redis
          - prometheus
    
      # Redis Exporter for Queue Redis
      redis-exporter-queue:
        image: oliver006/redis_exporter
        container_name: redis-exporter-queue
        ports:
          - "9122:9121"
        environment:
          REDIS_ADDR: "queue-redis:6379"
          REDIS_USER: "default"
          REDIS_PASSWORD: "password"
        depends_on:
          - queue-redis
          - prometheus
    ```

[[/resources/images/20250126-monitoring-1.png]]

[[/resources/images/20250126-monitoring-2.png]]