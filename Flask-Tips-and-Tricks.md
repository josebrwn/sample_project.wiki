## Restarting Flask Server While Making Code Changes

If you are developing in **flask** and need to restart the server repeatedly as you develop, here's an easy trick to make that possible:

```bash
export FLASK_ENV=development # verbose error messaging
export FLASK_DEBUG=1    # restarts server upon code changes
python3 your_app_name.py   
```

If you are running flask from **python** this is all you need. If you are running standalone flask you can also do this:

```bash
export FLASK_APP=your_app_name.py  
flask run  
```

To quickly check your flask settings try:

```bash
env | grep "FLASK"
```

And to unset them, use `unset`:

```bash
unset FLASK_APP
```
