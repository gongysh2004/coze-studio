# Coze Studio Architecture - UML Component Diagram

This diagram shows the component architecture of the Coze Studio system based on the Docker Compose configuration.

```mermaid
graph TB
    %% External Users
    User[👤 User]
    
    %% Web Layer
    Web[🌐 Coze Web<br/>Frontend Application<br/>Port: 8888]
    Nginx[🔧 Nginx<br/>Reverse Proxy<br/>Load Balancer]
    
    %% Application Layer
    Server[⚙️ Coze Server<br/>Backend Application<br/>Port: 8888/8889]
    
    %% Data Storage Layer
    MySQL[(🗄️ MySQL 8.4.5<br/>Primary Database<br/>Port: 3306)]
    Redis[(🔴 Redis 8.0<br/>Cache & Session Store<br/>Port: 6379)]
    Elasticsearch[(🔍 Elasticsearch 8.18.0<br/>Search Engine<br/>Port: 9200)]
    MinIO[(📦 MinIO<br/>Object Storage<br/>Port: 9000/9001)]
    Milvus[(🧠 Milvus v2.5.10<br/>Vector Database<br/>Port: 19530/9091)]
    
    %% Message Queue Layer
    NSQLookupd[📡 NSQ Lookupd<br/>Service Discovery<br/>Port: 4160/4161]
    NSQD[📨 NSQD<br/>Message Queue<br/>Port: 4150/4151]
    NSQAdmin[🔧 NSQ Admin<br/>Queue Management<br/>Port: 4171]
    
    %% Coordination Layer
    Etcd[(🔐 etcd 3.5<br/>Configuration Store<br/>Port: 2379/2380)]
    
    %% User Interactions
    User --> Web
    Web --> Nginx
    Nginx --> Server
    
    %% Server Dependencies
    Server --> MySQL
    Server --> Redis
    Server --> Elasticsearch
    Server --> MinIO
    Server --> Milvus
    
    %% Milvus Dependencies
    Milvus --> Etcd
    Milvus --> MinIO
    
    %% NSQ Dependencies
    NSQD --> NSQLookupd
    NSQAdmin --> NSQLookupd
    
    %% Styling
    classDef userClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef webClass fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef serverClass fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    classDef storageClass fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef queueClass fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    classDef configClass fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    
    class User userClass
    class Web,Nginx webClass
    class Server serverClass
    class MySQL,Redis,Elasticsearch,MinIO,Milvus storageClass
    class NSQLookupd,NSQD,NSQAdmin queueClass
    class Etcd configClass
```

## Architecture Overview

### Frontend Layer
- **Coze Web**: React/Vue.js frontend application
- **Nginx**: Reverse proxy and load balancer

### Application Layer
- **Coze Server**: Main backend application (Go/Java)

### Data Storage Layer
- **MySQL 8.4.5**: Primary relational database with Atlas migrations
- **Redis 8.0**: Caching and session storage
- **Elasticsearch 8.18.0**: Full-text search with SmartCN Chinese analyzer
- **MinIO**: S3-compatible object storage for files
- **Milvus v2.5.10**: Vector database for AI/ML embeddings

### Message Queue Layer
- **NSQ**: Distributed message queue system
  - NSQLookupd: Service discovery
  - NSQD: Message broker
  - NSQAdmin: Management interface

### Coordination Layer
- **etcd 3.5**: Distributed key-value store for configuration

## Key Features
- Health checks for all services
- Proper dependency management
- Volume persistence for data
- Network isolation with custom bridge network
- Environment-based configuration
