
# database orm
https://github.com/ariga/atlas


# architecture
![alt text](architecture.png)


# Check the models

export OPENAI_API_KEY=gpustack_3251a48fd5887a8d_4d09f7db7e885659b010dae6d56c8906

```
curl -s http://192.168.99.156:32080/v1-openai/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "qwen3",
    "messages": [
      {
        "role": "system",
        "content": "You are a helpful assistant."
      },
      {
        "role": "user",
        "content": "Hello!"
      }
    ],
    "stream": false
  }' | jq

```
update  ./docker-compose.yml for images by:
- add 'uhub.service.ucloud.cn/coze/' before image name. for example change mysql image into 'uhub.service.ucloud.cn/coze/mysql:8.4.5'

# config env
```
cp .env.example .env
```
modify the enbeding, rerank, ocr models in the '.env' file.

config models agent can use by:
- copying ../backend/conf/model/template/model_template_openai.yaml into ../backend/conf/model/ and modify it accrodingly. we can copy servral times in order to adding more models. to remember to make sure the ID is maintained.

# install
```
docker compose -f ./docker-compose.yml  --profile  '*' up -d
```

```
docker compose -f ./docker-compose.yml  --profile  '*' down -v
```
# more infor


minio console:
minioadmin/minioadmin123
http://192.168.99.128:9001/browser


mysql ui:

docker run --name cloudbeaver  -d -p 8978:8978 -v ./cloudbeaver:/opt/cloudbeaver/workspace dbeaver/cloudbeaver:25.2.0

http://192.168.99.128:8978

![alt text](cloudbeaver.png)

provide a model config

start coze backend
```
docker run --name coze-server -d -p 8888:8888 --network coze-studio-debug_coze-network \
-v ./.env:/app/.env -v ./../backend/conf:/app/resources/conf \
cozedev/coze-studio-server:0.3.16
```

docker stop coze-server; docker rm coze-server

```
docker run --name coze-web -d -p 38888:80 --network coze-studio-debug_coze-network \
      -v ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro \
      -v ./nginx/conf.d/default.conf:/etc/nginx/conf.d/default.conf:ro  \
cozedev/coze-studio-web:0.0.3
```

docker stop coze-web; docker rm coze-web

http://192.168.99.128:8888



