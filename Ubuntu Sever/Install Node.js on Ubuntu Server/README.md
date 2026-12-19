# **Install Node.js on Ubuntu Server**

You can install Node.js and npm on Ubuntu Server 22.04 / 24.04 LTS.

I recommend installing the **Node.js LTS version** using NodeSource. This is suitable for running Next.js applications, React projects, Express.js APIs, and other Node.js applications.

## **Step 1: Update Ubuntu**

```
sudo apt update
sudo apt upgrade -y
```

## **Step 2: Install Node.js LTS**

Run:

```
sudo apt install -y curl
```

Add the NodeSource repository:

```
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
```

Install Node.js:

```
sudo apt install -y nodejs
```

## **Step 3: Verify installation**

```
node -v
npm -v
npx -v
```

You should see the installed version numbers.

## **Step 4: Install build tools**

Useful for Node.js packages that require native compilation.

```
sudo apt install -y build-essential
```

## **Step 5: Create a test Node.js application**

```
mkdir node-test
cd node-test
```

Create a file:

```
nano app.js
```

Add:

```
const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Node.js Server Running Successfully!');
});

server.listen(3000, '0.0.0.0', () => {
    console.log('Server running on port 3000');
});
```

Run:

```
node app.js
```

Open in your browser:

```
http://YOUR_SERVER_IP:3000
```

If UFW is enabled, allow port 3000:

```
sudo ufw allow 3000/tcp
```

## **Step 6: Install PM2 (recommended)**

PM2 keeps your Node.js application running in the background and automatically restarts it if it crashes.

```
sudo npm install -g pm2
```

Run your application:

```
pm2 start app.js --name node-test
```

Useful PM2 commands:

```
pm2 list
pm2 logs
pm2 restart node-test
pm2 stop node-test
pm2 delete node-test
```

Enable startup after server reboot:

```
pm2 startup
```

Copy and execute the additional command PM2 displays, then:

```
pm2 save
```

## **Recommended server setup**

Since you're also configuring NGINX for your Next.js applications, this is a useful deployment architecture:

**Internet / Browser**

[https://yourdomain.com](https://yourdomain.com?utm_source=chatgpt.com)

**NGINX Reverse Proxy**

Port 80 / 443

**Node.js / Next.js**

Port 3000

**PostgreSQL / MySQL**

Database server

**Useful references:**

- [Official Node.js downloads](https://nodejs.org/en/download/current/?section=1\&utm_source=chatgpt.com)
- [NodeSource installation guide](https://nodesource.com/blog/Update-Node.js-versions-on-linux?utm_source=chatgpt.com)

**Next step:** Would you like to configure **Next.js + Node.js + PM2 + NGINX with your domain and SSL** on Ubuntu Server?
