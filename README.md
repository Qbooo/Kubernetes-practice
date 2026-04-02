# Kubernetes로 Spring Boot와 MySQL 배포하기

> 3개의 VM으로 구성된 Kubernetes 클러스터 위에 Spring Boot 애플리케이션과 MySQL 데이터베이스를 배포하는 실습입니다.  
> 단순한 컨테이너 실행을 넘어, 실무에서 쓰이는 Secret, ConfigMap, PVC, Ingress 개념을 직접 구성하며 익혔습니다.

<br>

## 실습 환경

| 노드 | 역할 | IP |
|:---:|:---:|:---:|
| server01 | Control Plane (마스터 노드) | 10.0.2.15 |
| server02 | Worker Node | 10.0.2.20 |
| server03 | Worker Node | 10.0.2.25 |

- Kubernetes : v1.30.14
- CNI(Container Network Interface) : Calico
- Container Runtime : containerd
- 애플리케이션 이미지 : `qbooo/step-empapp:1.1`
- 데이터베이스 : MySQL 8.0

<br>

## 클러스터 아키텍처

![cluster-architecture](images/cluster-architecture.svg)

Control Plane은 클러스터의 두뇌 역할을 담당합니다. API Server, etcd, Scheduler, Controller Manager가 server01에서 실행되며, 실제 애플리케이션 컨테이너는 Worker Node인 server02와 server03에 분산 배치됩니다.

모든 `kubectl` 명령은 server02에서 실행하였으며, 명령이 API Server(server01)로 전달되어 처리되는 방식입니다.

<br>

## 배포된 리소스 구조

![resource-map](./images/resource-map.svg)

외부 요청은 NodePort(31949)를 통해 Ingress Controller에 도달하고, Ingress가 정의된 라우팅 규칙에 따라 Spring Boot Service로 전달합니다. Spring Boot Pod는 `mysqldb`라는 Service 이름을 DNS로 조회하여 MySQL에 접근합니다.

<br>

## 배포 순서

Kubernetes는 리소스 간 의존 관계가 있기 때문에 아래 순서를 반드시 지켜야 합니다.

```
Namespace → Secret → ConfigMap → PVC → MySQL Deployment → MySQL Service → Spring Boot Deployment → Spring Boot Service → Ingress
```

<br>

### 사전 준비

<details>
<summary>1. local-path-provisioner 설치 - PVC 스토리지 지원</summary>

<br>

VM 환경에는 기본 StorageClass가 없습니다. PVC(PersistentVolumeClaim) 요청을 실제 노드 디스크로 자동 할당해주는 `local-path-provisioner`를 먼저 설치합니다.

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.26/deploy/local-path-storage.yaml

kubectl patch storageclass local-path \
  -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

설치 확인 :

```bash
kubectl get pods -n local-path-storage
# local-path-provisioner-xxx   1/1   Running
```

</details>

<details>
<summary>2. nginx Ingress Controller 설치 — 외부 HTTP 라우팅</summary>

<br>

Ingress 리소스는 라우팅 규칙 명세서에 불과합니다. 실제로 트래픽을 처리할 nginx 프록시 서버(Ingress Controller)를 별도로 설치해야 합니다.

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.1/deploy/static/provider/baremetal/deploy.yaml
```

설치 확인 :

```bash
kubectl get pods -n ingress-nginx
# ingress-nginx-controller-xxx   1/1   Running
```

> `Completed` 상태의 Pod는 설치 과정에서 한 번만 실행되는 Job으로, 정상입니다.

</details>

<br>

### Step 1 : Namespace

리소스를 논리적으로 격리하기 위한 네임스페이스를 생성합니다. 이후 모든 리소스는 `fisa` 네임스페이스 안에 배치됩니다.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: fisa
```

```bash
kubectl apply -f namespace.yaml
```

<br>

### Step 2 : Secret

DB 비밀번호와 같은 민감 정보를 저장합니다. Secret에 저장되는 값은 base64로 인코딩되어야 합니다.

```bash
echo -n 'user01' | base64   # dXNlcjAx
echo -n 'fisa'   | base64   # ZmlzYQ==
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
  namespace: fisa
type: Opaque
data:
  mysql-root-password: dXNlcjAx
  mysql-user: dXNlcjAx
  mysql-password: dXNlcjAx
  mysql-database: ZmlzYQ==
```

> base64는 암호화가 아닌 인코딩입니다. 실무에서는 Sealed Secrets 또는 HashiCorp Vault와 함께 사용하며, Git에 Secret 파일을 커밋하지 않습니다.

<br>

### Step 3 : ConfigMap - MySQL 초기화 SQL

MySQL 공식 이미지는 컨테이너 최초 실행 시 `/docker-entrypoint-initdb.d/` 디렉토리 안의 `.sql` 파일을 자동으로 실행합니다. 테이블 생성과 초기 데이터 삽입 SQL을 ConfigMap으로 만들어 해당 경로에 마운트합니다.

<details>
<summary>configmap-init.yaml 전체 내용 보기</summary>

<br>

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-init-script
  namespace: fisa
data:
  init.sql: |
    USE fisa;

    DROP TABLE IF EXISTS emp;
    DROP TABLE IF EXISTS dept;

    CREATE TABLE dept (
        deptno int NOT NULL,
        dname  varchar(20) NOT NULL,
        loc    varchar(20),
        CONSTRAINT pk_dept PRIMARY KEY (deptno)
    );

    CREATE TABLE emp (
        empno    int NOT NULL,
        ename    varchar(20),
        job      varchar(20),
        mgr      int,
        hiredate date,
        sal      numeric(7,2),
        comm     numeric(7,2),
        deptno   int,
        CONSTRAINT pk_emp PRIMARY KEY (empno)
    );

    ALTER TABLE emp
    ADD CONSTRAINT fk_emp_dept FOREIGN KEY (deptno)
    REFERENCES dept(deptno)
    ON DELETE NO ACTION ON UPDATE NO ACTION;

    ALTER TABLE emp CHANGE ename ename varchar(20) binary;

    INSERT INTO dept VALUES(10,'ACCOUNTING','NEW YORK');
    INSERT INTO dept VALUES(20,'RESEARCH','DALLAS');
    INSERT INTO dept VALUES(30,'SALES','CHICAGO');
    INSERT INTO dept VALUES(40,'OPERATIONS','BOSTON');

    -- 사원 데이터 14건 삽입
    INSERT INTO emp VALUES(7839,'KING','PRESIDENT',null,STR_TO_DATE('17-11-1981','%d-%m-%Y'),5000,null,10);
    INSERT INTO emp VALUES(7698,'BLAKE','MANAGER',7839,STR_TO_DATE('1-5-1981','%d-%m-%Y'),2850,null,30);
    INSERT INTO emp VALUES(7782,'CLARK','MANAGER',7839,STR_TO_DATE('9-6-1981','%d-%m-%Y'),2450,null,10);
    INSERT INTO emp VALUES(7566,'JONES','MANAGER',7839,STR_TO_DATE('2-4-1981','%d-%m-%Y'),2975,null,20);
    INSERT INTO emp VALUES(7788,'SCOTT','ANALYST',7566,DATE_ADD(STR_TO_DATE('13-7-1987','%d-%m-%Y'),INTERVAL -85 DAY),3000,null,20);
    INSERT INTO emp VALUES(7902,'FORD','ANALYST',7566,STR_TO_DATE('3-12-1981','%d-%m-%Y'),3000,null,20);
    INSERT INTO emp VALUES(7369,'SMITH','CLERK',7902,STR_TO_DATE('17-12-1980','%d-%m-%Y'),800,null,20);
    INSERT INTO emp VALUES(7499,'ALLEN','SALESMAN',7698,STR_TO_DATE('20-2-1981','%d-%m-%Y'),1600,300,30);
    INSERT INTO emp VALUES(7521,'WARD','SALESMAN',7698,STR_TO_DATE('22-2-1981','%d-%m-%Y'),1250,500,30);
    INSERT INTO emp VALUES(7654,'MARTIN','SALESMAN',7698,STR_TO_DATE('28-09-1981','%d-%m-%Y'),1250,1400,30);
    INSERT INTO emp VALUES(7844,'TURNER','SALESMAN',7698,STR_TO_DATE('8-9-1981','%d-%m-%Y'),1500,0,30);
    INSERT INTO emp VALUES(7876,'ADAMS','CLERK',7788,DATE_ADD(STR_TO_DATE('13-7-1987','%d-%m-%Y'),INTERVAL -51 DAY),1100,null,20);
    INSERT INTO emp VALUES(7900,'JAMES','CLERK',7698,STR_TO_DATE('3-12-1981','%d-%m-%Y'),950,null,30);
    INSERT INTO emp VALUES(7934,'MILLER','CLERK',7782,STR_TO_DATE('23-1-1982','%d-%m-%Y'),1300,null,10);

    CREATE USER IF NOT EXISTS 'user01'@'%' IDENTIFIED BY 'user01';
    GRANT ALL PRIVILEGES ON fisa.* TO 'user01'@'%';
    FLUSH PRIVILEGES;
```

</details>

<br>

### Step 4 : PVC - MySQL 영구 스토리지

컨테이너는 재시작되면 내부 데이터가 사라집니다. MySQL 데이터를 노드 디스크에 영구 저장하기 위해 PVC(PersistentVolumeClaim)를 생성합니다.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
  namespace: fisa
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
  storageClassName: local-path
```

> `ReadWriteOnce(RWO)` : 한 노드에서만 마운트 가능한 접근 모드입니다. MySQL은 단일 인스턴스로 운용하므로 RWO가 적합합니다.

> `local-path` StorageClass는 PVC가 실제 Pod에 붙는 순간 자동으로 `Bound` 상태가 됩니다. 생성 직후 `Pending`이 표시되는 것은 정상입니다.

<br>

### Step 5 : MySQL Deployment 와 Service

<details>
<summary>mysql-deployment.yaml 보기</summary>

<br>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
  namespace: fisa
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        ports:
        - containerPort: 3306
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: mysql-root-password
        - name: MYSQL_DATABASE
          value: fisa
        - name: MYSQL_USER
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: mysql-user
        - name: MYSQL_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: mysql-password
        volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql
        - name: mysql-init
          mountPath: /docker-entrypoint-initdb.d
      volumes:
      - name: mysql-storage
        persistentVolumeClaim:
          claimName: mysql-pvc
      - name: mysql-init
        configMap:
          name: mysql-init-script
```

</details>

MySQL Service의 이름은 반드시 `mysqldb`로 지정해야 합니다. `application.properties`에서 `jdbc:mysql://mysqldb:3306/fisa`로 접속하기 때문에, Service 이름이 곧 Spring Boot가 사용하는 DNS 주소가 됩니다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysqldb        # application.properties 의 URL 과 반드시 일치
  namespace: fisa
spec:
  selector:
    app: mysql
  ports:
  - port: 3306
    targetPort: 3306
  type: ClusterIP      # 외부에 노출하지 않음
```

<br>

### Step 6 : Spring Boot Deployment 와 Service

DB 접속 정보는 Secret에서 환경변수로 주입됩니다. Worker Node가 2개이므로 `replicas: 2`로 설정하여 각 노드에 하나씩 배치되도록 합니다.

<details>
<summary>springboot-deployment.yaml 보기</summary>

<br>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: empapp
  namespace: fisa
spec:
  replicas: 2
  selector:
    matchLabels:
      app: empapp
  template:
    metadata:
      labels:
        app: empapp
    spec:
      containers:
      - name: empapp
        image: qbooo/step-empapp:1.1
        ports:
        - containerPort: 8081
        env:
        - name: SPRING_DATASOURCE_URL
          value: "jdbc:mysql://mysqldb:3306/fisa?serverTimezone=Asia/Seoul&useSSL=false&allowPublicKeyRetrieval=true"
        - name: SPRING_DATASOURCE_USERNAME
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: mysql-user
        - name: SPRING_DATASOURCE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: mysql-password
```

</details>

Scheduler가 자동으로 두 Pod를 서로 다른 노드에 배치하였습니다. `kubectl get pods -o wide` 명령으로 확인할 수 있습니다.

```
empapp-xxx   Running   server02
empapp-yyy   Running   server03
```

<br>

### Step 7 : Ingress

외부 HTTP 요청을 `empapp-svc`로 연결하는 진입점입니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: empapp-ingress
  namespace: fisa
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /emp
        pathType: Prefix
        backend:
          service:
            name: empapp-svc
            port:
              number: 80
```

Ingress Controller의 NodePort를 확인하여 외부 접속 포트를 파악합니다.

```bash
kubectl get svc -n ingress-nginx
# ingress-nginx-controller   NodePort   80:31949/TCP
```

<br>

## 트러블슈팅

### Calico CrashLoopBackOff

![troubleshooting](./images/troubleshooting.svg)

<details>
<summary>상세 내용 보기</summary>

<br>

**증상**

```bash
kubectl get pods -n kube-system
# calico-node-b89jg   CrashLoopBackOff
# calico-node-xbg62   CrashLoopBackOff
```

Spring Boot 로그에서 아래 오류가 발생하였습니다.

```
java.net.UnknownHostException: mysqldb
```

**원인**

Calico 로그를 확인한 결과 다음 메시지가 반복되었습니다.

```
lookup localhost on 8.8.8.8:53: no such host
```

VM 생성 시 `/etc/hosts` 파일이 완전히 비어있어, Calico가 `localhost`를 외부 DNS 서버(8.8.8.8)에 질의하다가 계속 실패한 것이었습니다. Calico가 죽으면 Pod 간 네트워크가 전부 차단되어 DNS 조회 자체가 불가능해집니다.

**해결**

server02와 server03 모두에서 `/etc/hosts`를 복구합니다.

```bash
sudo tee /etc/hosts <<EOF
127.0.0.1 localhost
127.0.1.1 server02
10.0.2.15 server01
10.0.2.20 server02
10.0.2.25 server03
EOF
```

이후 calico-node DaemonSet을 재시작합니다.

```bash
kubectl rollout restart daemonset calico-node -n kube-system
```

</details>

<br>

### emp2 테이블 없음 (500 Internal Server Error)

<details>
<summary>상세 내용 보기</summary>

<br>

**증상**

일부 API에서 500 에러가 발생하였습니다.

**원인**

Spring Boot JPA 엔티티 클래스명이 `Emp2`로 선언되어 있어, Hibernate가 `emp2` 테이블을 조회하려 했습니다. 그러나 ConfigMap의 init.sql에서는 `emp` 테이블만 생성하였습니다.

**해결**

MySQL에 직접 접속하여 `emp2` 테이블을 생성합니다.

```bash
kubectl exec -it -n fisa deploy/mysql -- mysql -u user01 -puser01 fisa
```

```sql
DROP TABLE IF EXISTS emp2;
CREATE TABLE emp2 AS SELECT empno, deptno, ename, sal FROM emp;
```

</details>

<br>

## 최종 테스트 결과

```bash
# 전체 부서 조회
curl http://localhost:31949/emp/deptall

# 사원 조회
curl "http://localhost:31949/emp/get?ename=KING"

# 급여 조회
curl "http://localhost:31949/emp/salget?empno=7839&ename=KING"

# 부서별 사원 조회
curl "http://localhost:31949/emp/dept?deptno=10"
```

```json
[{"deptno":10,"dname":"ACCOUNTING","loc":"NEW YORK"},
 {"deptno":20,"dname":"RESEARCH","loc":"DALLAS"},
 {"deptno":30,"dname":"SALES","loc":"CHICAGO"},
 {"deptno":40,"dname":"OPERATIONS","loc":"BOSTON"}]
```

```json
{"empno":7839,"ename":"KING","sal":5000.0,"deptno":10}
```

<br>

## 배운 점

Kubernetes의 핵심은 **"원하는 상태를 선언하면 시스템이 알아서 맞춰준다"** 는 철학입니다.

Deployment를 작성하면 Controller Manager가 Pod 수를 유지하고, Scheduler가 적절한 노드를 선택하며, kubelet이 실제 컨테이너를 실행합니다. 개발자는 어느 서버에 배포할지 직접 지정하지 않아도 됩니다.

또한 Secret과 ConfigMap을 통해 애플리케이션 코드와 설정을 완전히 분리함으로써, 동일한 이미지를 개발과 운영 환경에 그대로 사용하면서 환경별 설정만 다르게 주입하는 구조를 직접 경험하였습니다.