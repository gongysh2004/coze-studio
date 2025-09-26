# Coze Studio - Simple Architecture Overview

## System Components

```mermaid
graph LR
    subgraph "Client Layer"
        U[👤 Users]
    end
    
    subgraph "Presentation Layer"
        W[🌐 Web Frontend]
        N[🔧 Nginx Proxy]
    end
    
    subgraph "Application Layer"
        S[⚙️ Coze Server]
    end
    
    subgraph "Data Layer"
        DB[(🗄️ MySQL)]
        C[(🔴 Redis)]
        ES[(🔍 Elasticsearch)]
        O[(📦 MinIO)]
        V[(🧠 Milvus)]
    end
    
    subgraph "Infrastructure Layer"
        MQ[📨 NSQ Queue]
        CFG[(🔐 etcd)]
    end
    
    U --> W
    W --> N
    N --> S
    S --> DB
    S --> C
    S --> ES
    S --> O
    S --> V
    V --> CFG
    V --> O
    S --> MQ
```

## Service Dependencies

| Service | Dependencies | Purpose |
|---------|-------------|---------|
| **Coze Web** | Coze Server | Frontend UI |
| **Coze Server** | MySQL, Redis, ES, MinIO, Milvus | Main application |
| **Milvus** | etcd, MinIO | Vector database |
| **NSQ Components** | NSQLookupd | Message queuing |
| **All Services** | coze-network | Internal communication |

## Port Configuration

| Service | Internal Port | External Port | Protocol |
|---------|---------------|---------------|----------|
| Coze Web | 80 | 8888 | HTTP |
| Coze Server | 8888/8889 | - | HTTP/gRPC |
| MySQL | 3306 | - | MySQL |
| Redis | 6379 | - | Redis |
| Elasticsearch | 9200 | - | HTTP |
| MinIO | 9000/9001 | - | HTTP |
| Milvus | 19530/9091 | - | gRPC/HTTP |
| NSQ Lookupd | 4160/4161 | - | TCP/HTTP |
| NSQD | 4150/4151 | - | TCP/HTTP |
| NSQ Admin | 4171 | - | HTTP |
| etcd | 2379/2380 | - | gRPC/HTTP |

## Key Features

- **High Availability**: Health checks and restart policies
- **Data Persistence**: Volume mounts for all data services
- **Scalability**: Message queue for async processing
- **Search**: Full-text search with Chinese language support
- **AI/ML**: Vector database for embeddings and similarity search
- **File Storage**: S3-compatible object storage
- **Configuration**: Centralized config management with etcd
