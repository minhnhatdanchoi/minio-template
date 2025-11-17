# MinIO Docker Deployment

## Chuẩn bị

Tạo thư mục dữ liệu:
```bash
sudo mkdir -p /home/ubuntu/minio/data
sudo chown -R $USER:$USER /home/ubuntu/minio/data
```

## Chạy MinIO
```bash
docker-compose up -d
```

## Truy cập MinIO

- **Web Console**: `http://<SERVER-IP>:9006`
- **S3 API**: `http://<SERVER-IP>:9005`