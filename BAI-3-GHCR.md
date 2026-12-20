# Bài 3 — Build và push image lên GitHub Container Registry

- Tài khoản GitHub: `pgtrunghd`
- Mã nguồn: [quickbite-payment-service](https://github.com/pgtrunghd/quickbite-payment-service)
- Image: `ghcr.io/pgtrunghd/payment-service:1.0.0`

## Xác thực

GitHub Container Registry dùng Personal Access Token (classic) khi xác thực bằng PAT. Quyền `write:packages` đủ để tải và đẩy image. Nhập token ẩn trong Terminal rồi truyền vào Docker qua `--password-stdin`.

```zsh
zsh -c 'read -rs "pat?Dán PAT GitHub rồi nhấn Enter: " && printf "\n" && printf "%s" "$pat" | docker login ghcr.io -u pgtrunghd --password-stdin'
```

Kết quả đăng nhập trong Terminal là `Login Succeeded`.

## Build image

```zsh
cd /Users/phamgiatrung/IdeaProjects/quickbite-payment-service
docker build -t payment-service:1.0.0 .
docker tag payment-service:1.0.0 ghcr.io/pgtrunghd/payment-service:1.0.0
```

Dockerfile dùng Java 21 để chạy kiểm thử và tạo JAR trong giai đoạn build, sau đó chạy JAR trong image Java 21 JRE.

## Kết quả

Build và kiểm thử Gradle đã thành công. Container Linux ARM64 đã khởi động và Tomcat lắng nghe ở cổng 8080.

```zsh
docker run -d --rm --name bai3-payment-service-check -p 127.0.0.1::8080 payment-service:1.0.0
docker logs bai3-payment-service-check
docker stop bai3-payment-service-check
```

## Push và xác minh trên GitHub Packages

```zsh
docker push ghcr.io/pgtrunghd/payment-service:1.0.0
docker buildx imagetools inspect ghcr.io/pgtrunghd/payment-service:1.0.0
```

GitHub Packages đã ghi nhận tag `1.0.0`. Digest của phiên bản trên GitHub Packages khớp với kết quả `docker push` và `docker buildx imagetools inspect`.

- Digest: `sha256:0c50c7317cf3c284131f87719d77d20915ed9e0f7df5be67de1d5e32c326a583`
- Chế độ hiển thị hiện tại: `public`
- Ảnh đính kèm được chụp khi package còn ở chế độ `private`: [ảnh chụp tag 1.0.0](BAI-3-GitHub-Packages-1.0.0.png).
- [Package payment-service](https://github.com/users/pgtrunghd/packages/container/package/payment-service)
- [Phiên bản 1.0.0 trên GitHub Packages](https://github.com/users/pgtrunghd/packages/container/payment-service/1805246704)

## Xử lý lỗi `denied: requested access to the resource is denied`

Kiểm tra PAT còn hạn và có quyền `write:packages`. Kiểm tra tài khoản dùng trong `docker login` có quyền ghi vào namespace. Tag đầy đủ phải có dạng `ghcr.io/pgtrunghd/payment-service:1.0.0` để Docker đẩy image lên đúng registry, namespace và phiên bản.

[Hướng dẫn GHCR của GitHub](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
