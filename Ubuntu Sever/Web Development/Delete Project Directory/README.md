To permanently delete the `small_shop` project directory from your Ubuntu server, run:

```
sudo rm -rf /var/www/small_shop
```

**Verify that it was deleted:**

```
ls -la /var/www/
```

**Important:** `rm -rf` permanently deletes the directory and all its contents without confirmation. Make sure the path is correct before executing.
