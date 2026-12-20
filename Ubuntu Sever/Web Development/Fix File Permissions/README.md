This error occurs because your current Ubuntu user (`prabhu`) does not have write permission for `/var/www/small_shop/index.html`.

You need to give your user ownership of the project directory.

### **Step 1: Change folder ownership**

Run this command in Ubuntu Server:

```
sudo chown -R $USER:$USER /var/www/small_shop
```

### **Step 2: Set folder permissions**

```
sudo chmod -R 755 /var/www/small_shop
```

### **Step 3: Verify permissions**

```
ls -la /var/www/small_shop
```

You should see `prabhu` as the owner.

### **Step 4: Restart NGINX**

```
sudo systemctl restart nginx
```

### **Step 5: Try VS Code again**

Open your project:

```
code /var/www/small_shop
```

Now try saving `index.html`.

### **Important: Recommended NGINX permissions**

For a development server, you can use:

```
sudo chown -R prabhu:www-data /var/www/small_shop
sudo find /var/www/small_shop -type d -exec chmod 755 {} \;
sudo find /var/www/small_shop -type f -exec chmod 644 {} \;
```

This allows:

- `prabhu` – edit project files.
- `www-data` – read files through NGINX.
- NGINX – serve your website.

**Avoid&#x20;**`chmod -R 777` because it gives everyone write access.
