### 서비스 시작

```
sudo systemctl enable --now redis-server
sudo systemctl status redis-server --no-pager
```

### 동작 확인

```
redis-cli ping
# PONG
```

### 포트 리슨 확인

```
ss -lntp | grep 6379
```

### 설정 파일 위치

```
/etc/redis/redis.conf
```


