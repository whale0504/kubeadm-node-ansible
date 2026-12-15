# 构建离线 iso 镜像文件命令参考

```shell
 docker buildx build \
     --no-cache \
     --platform linux/amd64 \
     --output type=local,dest=./output/amd64 \
     -f dockerfile.rocky9  .
```