

1. Once you cloned the repository and installed requirements, runs server with:

        python manage.py runserver 0.0.0.0:8000

2. With the server running you should be able to enter to the admin panel using:

        http://127.0.0.1:8000

3. With that you will be able to see your database but maybe should be interesting for you to delete it and create your own database. In this case you should create another admin user using Django tools.

4. Could be interesting to send information to the Galaxy, you just need to update this file with the correct IP's of your rid:

`https://github.com/LiquidGalaxyLAB/FAED/blob/master/faed_management_tool/faed_management/static/py_func/sendtoLG.py`


