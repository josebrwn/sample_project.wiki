## Restarting Flask Server

If you are developing in Flask and need to restart the server repeatedly as you develop, here's an easy trick to make that possible:

```
export FLASK_ENV=development 
export FLASK_DEBUG=1    
python3 your_app_name.py   
```

The first command gives you verbose error messaging, and the second restarts the server with every code change. Neat!

If you are running flask from python3 this is all you need to do but if you are running flask instead you can also do this:

```
export FLASK_APP=your_app_name.py  
flask run  
```
