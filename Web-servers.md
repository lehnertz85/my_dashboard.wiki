# Nginx or Apache

It's recommended to run the server in production mode. This involves navigating to my_dashboard -> my_dashbaord -> settings.py. You will need to change the lines:

    # Uncomment when running in development
    DEBUG = True

    # Uncomment when running in Production!!!
    # DEBUG = False

The default is DEBUG mode.
Once this is done, you can follow the instructions on this page: http://uwsgi-docs.readthedocs.io/en/latest/tutorials/Django_and_nginx.html

Nginx on [Windows](http://nginx.org/en/download.html) will work in a similar way. If you find a good tutorial I can post here. I did have it running a few months ago, but I've moved to Ubuntu since, so I don't recall what was required. I know it will work, though. 

If you want to use Apache, follow [these](https://docs.djangoproject.com/en/1.10/howto/deployment/wsgi/modwsgi/) instructions. I have not used these instructions, so if you find a better source let me know.

# Why Production?
`DEBUG=True` mode will make certain variables and secret stuff public. This can be fine if you don't serve My Dashboard through a public IP. If you do, you will want to change DEBUG to `False`

If you choose to keep DEBUG True, then you can use 
    python manage.py runserver 0.0.0.0:8000

or

    uwsgi --http :8000 --module my_dashboard.wsgi

Both commands will require a terminal window to be open. You can set a Scheduled Service (Windows) or create a Systemd script to autorun in case of a restart or shutdown.