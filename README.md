# k8s-shopping-platform-deploy
Complete end-to-end shopping platform deployed on Minikube, featuring NGINX, Node.js, Apache, MySQL, Redis, MongoDB and Kubernetes.


# **Deploy a complete shopping website on Minikube – MacBook M5**

My recommendation is to use the **Threadline Shop project** that you have uploaded. It already contains the application code, Dockerfiles, Kubernetes YAML manifests, database configurations, deployment scripts and testing scripts.

I have reviewed the guide and the ZIP structure. We can use this project to learn almost the entire application deployment flow that you would eventually use in a real-world Kubernetes environment.

We will approach this as a practical lab rather than just deploying YAML files. I will explain what each component does, why we need it, how traffic flows, and how you can troubleshoot it.

## **1. First understand what we are building**

We will create a small clothing shopping website called **Threadline**.

## **Our Kubernetes architecture**

**DMZ – Public-facing zone**

Public entry

**Customer browser**

shop.threadline.test

LoadBalancer VIP :80

Pod 1

**NGINX – Web**

Shopping website · Static HTML/CSS/JS

/api requests

Pod 2

**Node.js – Shop API**

Signup · Login · Products · Orders

**Internal zone – Non-DMZ**

Private access

Pod 3

**Apache – Admin Portal**

Manage users · Add/remove products · Orders

Separate internal LoadBalancer address; not forwarded by the public gateway.

**Database zone – Private**

**MySQL**

Users, orders

**Redis**

User cache

**MongoDB**

Clothing catalog

All database Services are ClusterIP – no external IP.

One replica per application/database for this demonstration. Three application pods plus three database pods.

**One important point:** You asked for NGINX, Apache, MySQL, Redis and MongoDB. I am adding one additional component – Node.js Shop API.

Why?

NGINX should serve the shopping website, not directly connect to MySQL or MongoDB. The Node.js API acts as the application/backend layer between the website and databases.

Without this API, you cannot properly demonstrate signup, login, caching, product management and orders.

## **2. What each component will do**

| Component  | Technology   | Responsibility                     |
| ---------- | ------------ | ---------------------------------- |
| Web        | NGINX        | Displays shopping website          |
| Backend    | Node.js      | Handles application requests       |
| Admin      | Apache + PHP | Manages website and products       |
| Database 1 | MySQL        | Stores registered users and orders |
| Database 2 | Redis        | Caches user information            |
| Database 3 | MongoDB      | Stores clothing product catalogue  |

### **How the data will flow**

**Example 1: Customer registration**

1. Customer opens the website.
2. Customer enters name, email and password.
3. NGINX receives the request.
4. NGINX forwards the request to Node.js.
5. Node.js saves customer information in MySQL.
6. Node.js also puts the user profile into Redis.
7. Customer receives a successful registration response.

**Example 2: Customer profile retrieval**

Suppose customer opens My Profile.

- First, Node.js checks Redis.
- If information is available, Redis returns it.
- If information is unavailable, Node.js fetches it from MySQL.
- Node.js saves the fetched information in Redis for the next request.

This is called the **Cache-Aside pattern**.

**Example 3: Admin adds a product**

1. Admin logs into Apache portal.
2. Admin enters product name, price and stock.
3. Apache/PHP sends the information to MongoDB.
4. MongoDB saves the product.
5. Customer refreshes the shopping website.
6. Node.js fetches the updated product list from MongoDB.

The uploaded project implements these three workflows.&#x20;

Pasted text.txt



## **3. Understand the Kubernetes concepts before deployment**

These are the concepts you need to understand if you eventually want to manage your real infrastructure.

| Kubernetes concept | Simple explanation            | Our example                |
| ------------------ | ----------------------------- | -------------------------- |
| Node               | Server running Kubernetes     | Your Minikube VM           |
| Pod                | Runs an application container | NGINX pod                  |
| Deployment         | Maintains application pods    | Web and API                |
| StatefulSet        | Runs stateful applications    | MySQL, Redis, MongoDB      |
| Namespace          | Logical separation            | DMZ, Internal, Data        |
| Service            | Stable address for a pod      | mysql.data                 |
| LoadBalancer       | External entry point          | Web VIP                    |
| ConfigMap          | Non-secret configuration      | DB hostname                |
| Secret             | Passwords and credentials     | MySQL password             |
| PVC                | Persistent disk               | MySQL storage              |
| NetworkPolicy      | Firewall between pods         | Prevent NGINX accessing DB |

A particularly important concept is Kubernetes Service DNS.

For example:

`mysql.data.svc.cluster.local`

This is the internal DNS address of MySQL.

Your Node.js application will connect to this name, not to a hardcoded IP address.

If the MySQL pod restarts and receives a different IP, the Service DNS name remains the same.

## **4. Prepare your MacBook M5**

We will use:

- Minikube – local Kubernetes cluster.
- kubectl – command-line interface to Kubernetes.
- vfkit – Apple's virtualization framework driver.
- MetalLB – LoadBalancer implementation.
- Calico – networking and NetworkPolicy enforcement.
- socat – simulates a gateway/firewall port forwarding.

Docker Desktop is not required. The project builds application images inside Minikube.

### **Step 1 – Check your Mac**

Open Terminal and execute:

```
sw_vers
uname -m
brew --version
```

Expected architecture:

```
arm64
```

Your M5 is Apple Silicon, so we will use the `vfkit` driver.

The project recommends approximately 8 GB of free RAM and 30 GB of disk for the Minikube VM.

### **Step 2 – Extract your project**

You uploaded `threadline-k8s.zip`.

Extract it. You should get this folder structure:

```
threadline-k8s/
│
├── apps/
│   ├── web/
│   │   ├── Dockerfile
│   │   ├── nginx.conf
│   │   └── html/
│   │       └── index.html
│   │
│   ├── shop-api/
│   │   ├── Dockerfile
│   │   ├── server.js
│   │   └── package.json
│   │
│   └── admin/
│       ├── Dockerfile
│       └── src/
│
├── k8s/
│   ├── 00-namespaces.yaml
│   ├── 01-metallb-pools.yaml
│   ├── 10-data/
│   ├── 20-dmz/
│   ├── 30-internal/
│   ├── 40-network-policies.yaml
│   └── secrets.env.example
│
└── scripts/
    ├── 00-install-tools.sh
    ├── 01-start-cluster.sh
    ├── 02-install-metallb.sh
    ├── 03-build-images.sh
    ├── 04-deploy.sh
    ├── 05-dns.sh
    ├── 06-test.sh
    ├── 07-gateway.sh
    └── 08-cleanup.sh
```

Open Terminal and navigate to the extracted folder:

```
cd ~/Downloads/threadline-k8s
```

Make scripts executable:

```
chmod +x scripts/*.sh
```

Check:

```
ls scripts
ls k8s
```

## **5. Install Kubernetes and supporting tools**

### **Step 3 – Install Minikube, kubectl and vfkit**

Run:

```
./scripts/00-install-tools.sh
```

The script installs:

| Tool         | Purpose                        |
| ------------ | ------------------------------ |
| Minikube     | Creates Kubernetes cluster     |
| kubectl      | Communicates with Kubernetes   |
| vfkit        | Runs Minikube VM               |
| socat        | Gateway simulation             |
| vmnet-helper | Provides VM networking support |

Verify:

```
minikube version
kubectl version --client
```

If macOS asks for permission to install or execute a networking helper, review the permission request before approving it.

### **Step 4 – Create your Kubernetes cluster**

Run:

```
./scripts/01-start-cluster.sh
```

The script executes:

```
minikube start -p shop \
  --driver vfkit \
  --network vmnet-shared \
  --cni calico \
  --cpus 4 \
  --memory 8g \
  --disk-size 30g
```

Let's understand the command.

| Parameter                | Meaning                                 |
| ------------------------ | --------------------------------------- |
| `-p shop`                | Cluster name                            |
| `--driver vfkit`         | Uses Apple's virtualization             |
| `--network vmnet-shared` | Creates a VM network reachable from Mac |
| `--cni calico`           | Enables network policies                |
| `--cpus 4`               | Allocates 4 CPUs                        |
| `--memory 8g`            | Allocates 8 GB RAM                      |
| `--disk-size 30g`        | Allocates 30 GB disk                    |

This creates one Kubernetes node (one VM) on your Mac.

Check:

```
kubectl get nodes -o wide
```

Expected:

```
NAME   STATUS   ROLES
shop   Ready    control-plane
```

Check the Minikube IP:

```
minikube -p shop ip
```

For example:

```
192.168.105.2
```

This is the IP of your Kubernetes node, not your public internet IP.



Milestone 1

&#x20;Your Kubernetes cluster is running.



## **6. Create separate DMZ, Internal and Database zones**

### **Step 5 – Understand namespaces**

We will create three namespaces.

**Namespace: dmz**

Public application

- NGINX
- Node.js API

  **Namespace: internal**

  Admin application
- Apache Admin

  **Namespace: data**

  Private data
- MySQL
- Redis
- MongoDB

Why separate namespaces?

Suppose your public website gets compromised.

You don't want the attacker to have direct access to your database or admin portal.

Namespaces help us organize the applications. NetworkPolicies will provide the actual pod-level traffic restrictions.

### **Step 6 – Create namespaces**

The deployment script will do this automatically, but you can understand it by executing:

```
kubectl apply -f k8s/00-namespaces.yaml
```

Verify:

```
kubectl get namespaces
```

Expected:

```
NAME       STATUS
default    Active
dmz        Active
internal   Active
data       Active
```

## **7. Configure the LoadBalancer – MetalLB**

This is one of the most important parts of your learning.

In a cloud environment, the cloud provider can assign external IPs to Kubernetes LoadBalancer Services.

In a local Minikube environment, we need MetalLB to provide this functionality.

### **Step 7 – Install MetalLB**

Run:

```
./scripts/02-install-metallb.sh
```

This installs MetalLB and configures two IP pools.

For example:

| Zone     | VIP             | Purpose          |
| -------- | --------------- | ---------------- |
| DMZ      | 192.168.105.200 | Shopping website |
| Internal | 192.168.105.210 | Admin portal     |

**How LoadBalancer mapping works**

**192.168.105.200:80**

DMZ LoadBalancer VIP

**NGINX Service**

Port 80 → Container port 8080

**NGINX Pod**

The LoadBalancer Service gives a stable IP to the application.

The pod IP can change. The Service remains the stable entry point.

**Important networking consideration:** The supplied MetalLB configuration assumes the Minikube VM is on a shared network and that the two chosen addresses are free on that network. Do not assume `.200` and `.210` are available without checking. The installation script also assumes a suitable `/24`-style subnet. If your actual Minikube networking differs, adjust the pool addresses before deployment.

Verify:

```
kubectl get pods -n metallb-system
kubectl get ipaddresspools -n metallb-system
```

## **8. Build your application images**

Now we have Kubernetes running. But Kubernetes needs container images to run applications.

For this project, we need three custom images:

1. NGINX website.
2. Node.js backend.
3. Apache/PHP admin.

### **Step 8 – Understand Dockerfiles**

For example, your NGINX Dockerfile packages the website and NGINX configuration into an image.

Conceptually:

```
FROM nginxinc/nginx-unprivileged:1.27-alpine

COPY html/ /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 8080
```

The Node.js image packages the backend:

```
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --omit=dev

COPY server.js .

EXPOSE 3000

CMD ["node", "server.js"]
```

The Apache image uses PHP and installs database extensions:

```
FROM php:8.3-apache

RUN docker-php-ext-install pdo_mysql

COPY src/ /var/www/html/

EXPOSE 8080
```

These are simplified illustrations; use the actual Dockerfiles supplied in your ZIP because the admin also needs Redis and MongoDB extensions, and the images have specific port configurations.

### **Step 9 – Build images inside Minikube**

Run:

```
./scripts/03-build-images.sh
```

The script runs:

```
minikube -p shop image build -t shop-web:1.0 apps/web

minikube -p shop image build -t shop-api:1.0 apps/shop-api

minikube -p shop image build -t shop-admin:1.0 apps/admin
```

Why build inside Minikube?

Because Kubernetes needs to find the images in the environment where the containers run.

By building inside Minikube, you don't need to push the images to Docker Hub or another registry for this demo.

Verify:

```
minikube -p shop image ls
```

You should see:

```
shop-web
shop-api
shop-admin
```

The first build can take some time, especially Apache, because the MongoDB PHP driver needs to be compiled.



Milestone 2

&#x20;Your three application images are ready.



## **9. Deploy databases first**

Now we are getting to the actual application deployment.

We will start with databases because the application needs them to function.

### **Step 10 – Understand database deployment**

Your project uses Kubernetes StatefulSets for databases.

Why StatefulSet instead of Deployment?

Because databases need persistent storage and stable identity.

For example, if MySQL restarts, we want the database information to remain available.

| Database | Kubernetes object | Storage | Data               |
| -------- | ----------------- | ------- | ------------------ |
| MySQL    | StatefulSet       | 2 GB    | Users and orders   |
| Redis    | StatefulSet       | 1 GB    | User cache         |
| MongoDB  | StatefulSet       | 2 GB    | Clothing catalogue |

Each database also has a ClusterIP Service.

| Service | Internal address             | Port  |
| ------- | ---------------------------- | ----- |
| mysql   | mysql.data.svc.cluster.local | 3306  |
| redis   | redis.data.svc.cluster.local | 6379  |
| mongo   | mongo.data.svc.cluster.local | 27017 |

### **Step 11 – Understand persistent storage**

A PersistentVolumeClaim (PVC) is a request for storage.

For example:

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-storage
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
```

The actual project uses `volumeClaimTemplates` in its StatefulSets, which automatically creates a PVC for each database pod.

This means:

- MySQL data survives a pod restart.
- MongoDB data survives a pod restart.
- Redis data is persisted using append-only files.

### **Step 12 – Deploy all databases**

The deployment script handles the database deployment automatically.

First, it creates Kubernetes Secrets containing database passwords.

Then it deploys:

```
kubectl apply -f k8s/10-data/
```

You can also inspect the individual files:

```
cat k8s/10-data/mysql.yaml

cat k8s/10-data/redis.yaml

cat k8s/10-data/mongo.yaml
```

Wait for the databases:

```
kubectl -n data rollout status statefulset/mysql

kubectl -n data rollout status statefulset/redis

kubectl -n data rollout status statefulset/mongo
```

Verify:

```
kubectl get pods -n data
```

Expected:

```
mysql-0    Running
redis-0    Running
mongo-0    Running
```

Check persistent volumes:

```
kubectl get pvc -n data
```

Expected:

```
mysql-data-mysql-0    Bound
redis-data-redis-0    Bound
mongo-data-mongo-0    Bound
```

The exact PVC names are generated by the StatefulSet templates.



Milestone 3

&#x20;All three databases are running.



## **10. Deploy the public shopping website**

Now we will deploy NGINX and Node.js.

### **Step 13 – Deploy Node.js backend**

First understand the application code.

Open:

```
apps/shop-api/server.js
```

This file contains the API logic.

Some important API endpoints are:

| API             | Function                                |
| --------------- | --------------------------------------- |
| `/api/health`   | Checks database connectivity            |
| `/api/products` | Retrieves products from MongoDB         |
| `/api/signup`   | Registers new users                     |
| `/api/login`    | Authenticates users                     |
| `/api/me`       | Retrieves user profile from Redis/MySQL |
| `/api/orders`   | Places an order                         |

For example, the code connects to MySQL using:

```
const db = mysql.createPool({
  host: env.MYSQL_HOST,
  port: +env.MYSQL_PORT,
  database: env.MYSQL_DATABASE,
  user: env.MYSQL_USER,
  password: env.MYSQL_PASSWORD
});
```

Notice something important.

There is no hardcoded MySQL IP.

The hostname comes from Kubernetes configuration.

The project uses these variables:

```
MYSQL_HOST=mysql.data.svc.cluster.local
REDIS_HOST=redis.data.svc.cluster.local
MONGO_HOST=mongo.data.svc.cluster.local
```

This is how applications communicate inside Kubernetes.

### **Step 14 – Deploy the backend**

The full deployment script will apply the manifest:

```
kubectl apply -f k8s/20-dmz/shop-api.yaml
```

The backend gets a ClusterIP Service.

It does not receive a separate LoadBalancer IP.

Why?

Because customers should not directly access the Node.js API through a separate public address. NGINX forwards `/api/` requests to the backend.

### **Step 15 – Deploy NGINX**

Your NGINX configuration is:

```
apps/web/nginx.conf
```

The most important configuration is the reverse proxy:

```
location /api/ {
    proxy_pass http://shop-api.dmz.svc.cluster.local:3000;
}
```

This means:

- Customer requests `/` → NGINX serves the website.
- Customer requests `/api/products` → NGINX forwards to Node.js.
- Node.js communicates with databases.
- The response travels back to the browser.

This is called a reverse proxy.

Deploy:

```
kubectl apply -f k8s/20-dmz/web.yaml
```

Now check:

```
kubectl get pods -n dmz

kubectl get svc -n dmz
```

Expected:

```
NAME        TYPE           EXTERNAL-IP
web         LoadBalancer   192.168.105.200
shop-api    ClusterIP      None
```

The ClusterIP may be an actual internal IP; the example above uses `None` only to indicate that there is no external IP for the API.

Your actual web Service should receive the MetalLB VIP.

## **11. Deploy the private Admin portal**

### **Step 16 – Understand Apache**

Your admin application uses:

- Apache HTTP Server.
- PHP.
- MySQL extension.
- Redis extension.
- MongoDB extension.

Open:

```
apps/admin/src/index.php
```

This contains the admin portal interface.

The admin portal will have:

1. User management.
2. Product management.
3. Order management.
4. Redis cache management.

For example:

- Admin adds a T-shirt.
- PHP inserts the product into MongoDB.
- Customer refreshes the shop.
- Product appears on the website.

### **Step 17 – Deploy Apache**

Run:

```
kubectl apply -f k8s/30-internal/admin.yaml
```

Check:

```
kubectl get pods -n internal

kubectl get svc -n internal
```

Expected:

```
NAME     TYPE           EXTERNAL-IP
admin    LoadBalancer   192.168.105.210
```

Your admin portal is now available through the internal VIP.

However, remember that this is a laptop simulation, not a genuine isolated corporate network. The supplied admin NetworkPolicy currently does not restrict the source IP. We will need to correct that for a production deployment.

## **12. Deploy everything using the master deployment script**

The individual commands above help you understand what happens at each stage.

For the actual first deployment, you can alternatively let the supplied script do the work in the correct order.

**If you have already manually deployed the resources, don't worry:&#x20;**`kubectl apply`**&#x20;is generally repeatable.**

From your project directory:

```
./scripts/04-deploy.sh
```

This script:

1. Creates namespaces.
2. Creates Secrets.
3. Deploys MySQL.
4. Deploys Redis.
5. Deploys MongoDB.
6. Deploys Node.js API.
7. Deploys NGINX.
8. Deploys Apache Admin.
9. Applies NetworkPolicies.
10. Displays LoadBalancer IPs.

It generates random database passwords if `k8s/secrets.env` does not exist.

The demo admin login is:

```
Username: admin
Password: admin123
```

Do not use these credentials outside your isolated demo.

### **Verify the entire environment**

Run:

```
kubectl get pods -A
```

You should see approximately these application pods:

| Namespace | Pod      | Expected |
| --------- | -------- | -------- |
| dmz       | web      | Running  |
| dmz       | shop-api | Running  |
| internal  | admin    | Running  |
| data      | mysql-0  | Running  |
| data      | redis-0  | Running  |
| data      | mongo-0  | Running  |

Check Services:

```
kubectl get svc -A
```

Check storage:

```
kubectl get pvc -A
```

Check NetworkPolicies:

```
kubectl get networkpolicy -A
```



Milestone 4

&#x20;Your complete shopping application is deployed.



## **13. Configure domain pointing**

Now we will configure local domain names.

In the real world, you would configure DNS records.

For this local demo, we will use `/etc/hosts`.

### **Step 18 – Configure local DNS**

Run:

```
./scripts/05-dns.sh
```

This adds two records to your Mac:

```
192.168.105.200 shop.threadline.test

192.168.105.210 admin.threadline.test
```

These IPs are examples; use the actual IPs assigned by MetalLB.

What does this mean?

When you type:

```
shop.threadline.test
```

Your Mac resolves the name to the NGINX LoadBalancer VIP.

When you type:

```
admin.threadline.test
```

Your Mac resolves the name to the Apache Admin VIP.

Open your browser:

**Customer website**

## **shop.threadline.test**

NGINX → Node.js → Databases

**Admin portal**

## **admin.threadline.test**

Apache → Databases

These `.test` names are local demonstration names, not publicly registered domains.

## **14. Configure the gateway – simulate public IP and firewall NAT**

This is particularly important because you want to understand how traffic enters a real data centre.

In a production environment, the traffic flow generally looks like:

```
Internet
   |
   v
Public IP (Firewall)
   |
   v
Firewall DNAT / NAT
   |
   v
LoadBalancer VIP
   |
   v
NGINX
   |
   v
Application API
```

We will simulate this using your MacBook.

### **Step 19 – Find your Mac Wi-Fi IP**

Execute:

```
ipconfig getifaddr en0
```

Example:

```
192.168.1.23
```

This is your Mac's local Wi-Fi IP, not your ISP's public IP.

### **Step 20 – Configure gateway forwarding**

Run:

```
./scripts/07-gateway.sh
```

The script creates this forwarding rule:

**Simulated gateway mapping**

**192.168.1.23:8080**

Mac Wi-Fi IP

socat – Gateway / NAT simulation

**192.168.105.200:80**

DMZ LoadBalancer VIP

**NGINX Pod**

Now open your phone, connected to the same Wi-Fi network:

```
http://192.168.1.23:8080
```

Your shopping website should open.

This demonstrates the gateway forwarding concept.

**Important security clarification:** This is only a LAN demonstration. Your Mac's Wi-Fi address is normally private (RFC1918), not an internet-routable public IP. Do not configure router port forwarding or expose this demo to the internet.

Also, the internal admin VIP is not automatically protected by a real internal VLAN. The Mac can access it, and other devices might be able to reach it if their network has a route to the Minikube network. We will discuss production isolation below.

## **15. Test the complete application**

Now comes the most interesting part: testing whether all components are communicating correctly.

### **Step 21 – Run automated tests**

Execute:

```
./scripts/06-test.sh
```

The script tests three areas.

| Test group | What it checks                         |
| ---------- | -------------------------------------- |
| A          | Website, API and database connectivity |
| B          | Admin portal and database connectivity |
| C          | NetworkPolicies and database isolation |

Expected result:

```
Result: 17 passed, 0 failed
```

This is the expected result described in the project guide, not a result I have executed on your Mac.

### **Step 22 – Test manually through the browser**

Let's test the business workflow.

**Test 1: Customer registration**

Open:

```
http://shop.threadline.test
```

Register a new customer.

The expected flow:

```
Customer
   |
   v
NGINX
   |
   v
Node.js API
   |
   +------> MySQL (save user)
   |
   +------> Redis (cache user)
```

**Test 2: Redis cache**

Click the profile retrieval button twice.

Expected:

First request:

```
source: redis (cache hit)
```

The signup process already placed the new user's profile into Redis.

To demonstrate a cache miss, evict the Redis key using the admin portal.

Then request the profile again:

```
source: mysql (cache miss -> now cached in redis)
```

Next request:

```
source: redis (cache hit)
```

**Test 3: Product management**

Open:

```
http://admin.threadline.test
```

Login:

```
admin / admin123
```

Add a new product:

```
Product: Blue Cotton Shirt
Price: 799
Stock: 20
Category: Shirts
```

Save it.

Now go back to the shopping website and refresh.

The new product should appear.

You can also hide or remove the product from the admin portal.

**Test 4: Verify MySQL**

Run:

```
kubectl -n data exec -it mysql-0 -- sh
```

Then:

```
mysql -uroot -p
```

After entering the MySQL password:

```
USE shop;

SELECT * FROM users;

SELECT * FROM orders;
```

**Test 5: Verify MongoDB**

```
kubectl -n data exec -it mongo-0 -- mongosh
```

Then:

```
use catalog

db.products.find().pretty()
```

**Test 6: Verify Redis**

```
kubectl -n data exec -it redis-0 -- sh
```

Then:

```
redis-cli -a YOUR_REDIS_PASSWORD
```

Execute:

```
KEYS user:*
```

Check a particular user's cache:

```
GET user:1
```

Check expiry:

```
TTL user:1
```

The profile cache should have a maximum TTL of 600 seconds (10 minutes).

## **16. Understand the difference between your local setup and production**

This is the most important part if your objective is to eventually deploy applications on your real infrastructure.

Your local Minikube setup teaches the architecture, but it does not provide genuine network segmentation or production-grade availability.

| Component        | MacBook Minikube                     | Real-world deployment              |
| ---------------- | ------------------------------------ | ---------------------------------- |
| Kubernetes nodes | One VM                               | Multiple worker nodes              |
| NGINX            | One pod                              | Multiple replicas                  |
| Apache Admin     | One pod                              | Multiple replicas                  |
| MySQL            | One StatefulSet pod                  | HA database or managed database    |
| Redis            | One StatefulSet pod                  | Redis HA/cluster                   |
| MongoDB          | One StatefulSet pod                  | Replica set                        |
| DMZ              | Logical namespace + network policies | Dedicated DMZ VLAN/subnet          |
| Internal         | Logical namespace                    | Internal VLAN/subnet               |
| LoadBalancer     | MetalLB                              | F5, cloud LB, HAProxy, MetalLB     |
| Gateway          | socat                                | Firewall / NAT gateway             |
| DNS              | `/etc/hosts`                         | DNS server                         |
| Storage          | Minikube PVC                         | SAN, NAS, CSI storage              |
| Security         | Demo credentials and policies        | SSO, TLS, Vault, firewall controls |

### **A production architecture I would work towards**

**Internet / Customers**

**Firewall / Public IP / DNAT**

**DMZ LoadBalancer / Ingress**

**DMZ Kubernetes worker nodes**

NGINX

Node.js API

Controlled network access

**Internal Kubernetes worker nodes**

Apache Admin

**Database subnet**

MySQL

Redis

MongoDB

For a real environment, make these changes:

1. Create separate DMZ, internal and database VLANs.
2. Put public-facing NGINX behind the firewall and LoadBalancer.
3. Keep the admin portal accessible only through office network or VPN.
4. Restrict database connections to approved application pods and ports.
5. Configure TLS certificates and HTTPS.
6. Replace default admin credentials with proper authentication and authorization.
7. Configure backups and database recovery.
8. Use multiple Kubernetes nodes and replicas.

**One correction needed in your supplied demo:** The NetworkPolicy named `allow-office-to-admin` currently has no source restriction. It therefore allows traffic from any source at the Kubernetes NetworkPolicy level. For production, restrict it using an `ipBlock` containing your actual office/VPN CIDR. Also, use genuine network segmentation rather than relying on different MetalLB pools on the same shared network.

## **17. Important Kubernetes commands to learn**

Keep this list handy. You will use these commands frequently.

| Command                                   | Purpose                |
| ----------------------------------------- | ---------------------- |
| `kubectl get nodes`                       | List Kubernetes nodes  |
| `kubectl get pods -A`                     | List all pods          |
| `kubectl get svc -A`                      | List Services          |
| `kubectl get deployments -A`              | List deployments       |
| `kubectl get statefulsets -A`             | List StatefulSets      |
| `kubectl get pvc -A`                      | List storage claims    |
| `kubectl get netpol -A`                   | List firewall policies |
| `kubectl describe pod POD -n NAMESPACE`   | Troubleshoot pod       |
| `kubectl logs POD -n NAMESPACE`           | Application logs       |
| `kubectl get events -A`                   | Cluster events         |
| `kubectl exec -it POD -n NAMESPACE -- sh` | Enter a container      |

### **Learn how Kubernetes heals applications**

Try this:

```
kubectl -n dmz delete pod -l app=shop-api
```

Now:

```
kubectl get pods -n dmz -w
```

Kubernetes automatically creates a replacement pod because the Deployment maintains the desired number of replicas.

This is one of the fundamental advantages of Kubernetes.

### **If something doesn't work**

Use these commands first:

```
kubectl get pods -A

kubectl get events -A --sort-by=.lastTimestamp

kubectl describe pod POD_NAME -n NAMESPACE

kubectl logs deployment/shop-api -n dmz
```

If MetalLB or the shared VM networking causes trouble, you can use this simpler fallback to access the website from your Mac:

```
kubectl -n dmz port-forward svc/web 8080:80
```

Open:

```
http://localhost:8080
```

This bypasses the MetalLB and gateway portions, allowing you to troubleshoot the application separately.

## **18. My suggested learning sequence**

Don't try to learn everything in one day. I would approach it in five practical stages.

1. **Stage 1 – Kubernetes fundamentals**

   Start here
   - Install Minikube.
   - Understand nodes, pods and namespaces.
   - Deploy NGINX.
   - Understand Services and pod networking.
2. **Stage 2 – Application deployment**
   - Build Docker images.
   - Deploy Node.js.
   - Deploy Apache.
   - Configure NGINX reverse proxy.
   - Understand ConfigMaps and Secrets.
3. **Stage 3 – Database integration**
   - Deploy MySQL.
   - Deploy Redis.
   - Deploy MongoDB.
   - Understand StatefulSets and PVCs.
   - Test application-to-database connectivity.
4. **Stage 4 – Networking and security**
   - Deploy MetalLB.
   - Configure LoadBalancer VIPs.
   - Configure domain names.
   - Configure gateway forwarding.
   - Apply NetworkPolicies.
5. **Stage 5 – Production architecture**
   - Deploy Ingress.
   - Configure HTTPS.
   - Configure multiple replicas.
   - Configure monitoring and logging.
   - Understand HA, backups and disaster recovery.

## **19. A few things I want you to understand particularly well**

Since you want to adapt this architecture to a larger on-premise Kubernetes deployment, focus on these concepts:

| Priority | Concept                               | Why it matters                        |
| -------- | ------------------------------------- | ------------------------------------- |
| 1        | Pod vs Deployment vs StatefulSet      | Application and database management   |
| 2        | ClusterIP vs NodePort vs LoadBalancer | Application connectivity              |
| 3        | Ingress vs LoadBalancer               | Managing multiple domains             |
| 4        | Namespace vs VLAN                     | Logical vs physical network isolation |
| 5        | NetworkPolicy                         | Security between application zones    |
| 6        | PVC and StorageClass                  | Persistent database storage           |
| 7        | ConfigMap and Secrets                 | Configuration management              |
| 8        | Readiness and Liveness probes         | Application health                    |
| 9        | Requests and Limits                   | Resource allocation                   |
| 10       | HA and replicas                       | Production availability               |

## **20. Let's make this a hands-on learning exercise**

I suggest we do not execute all the commands at once.

Start with Minikube installation and cluster creation. Once you finish, share the output of these three commands:

```
minikube -p shop status
```

```
kubectl get nodes -o wide
```

```
kubectl get namespaces
```

I can then guide you through the next stage, explain the YAML files line by line, and help troubleshoot any errors before moving to the next deployment.

**The objective is that by the end of this exercise, you should be able to take an application, containerize it, deploy it on Kubernetes, configure its networking, connect databases, expose it through a LoadBalancer and troubleshoot it independently.**
