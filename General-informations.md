Links

* Django app administration: http://localhost/admin/

## More

### Update Apache server
# General informations

Change server

```
cd GO-TO-DJANGO-APP-DIRECTORY
sudo git pull
sudo service apache2 reload
```

If you have some new lines in requirements.txt, then additionally, before reloading the apache-server:

```
source /var/opt/venv/ink-server/bin/activate
pip install -r requirements.txt
```

...and if you add/change a line in ink/settings.py, then you will also have to do it manually on the server.