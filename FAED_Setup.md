

1. Once you cloned the repository and installed requirements, runs server with:

        python manage.py runserver 0.0.0.0:8000

2. With the server running you should be able to enter to the admin panel using:

        http://127.0.0.1:8000

3. With that you will be able to see your database but maybe should be interesting for you to delete it and create your own database. In this case you should create another admin user using Django tools.

4. Could be interesting to send information to the Galaxy, you just need to update this file with the correct IP's of your rid:

`https://github.com/LiquidGalaxyLAB/FAED/blob/master/faed_management_tool/faed_management/static/py_func/sendtoLG.py`

5. Moreover we have to take care of another file who is in charge to decide if a drone can or can not flight:

`https://github.com/LiquidGalaxyLAB/FAED/blob/master/faed_management_tool/faed_management/views.py`

Important functions

**_find_emergency_path()_**

Change the url from your city, we're actually using Lleida. If you want to avoid the weather stuff just remove or comment this block:
    
try:
            if data['wind']['speed'] >= MAX_WIND_SPEED or bool(data['rain']):
                print data['rain']
            print data['wind']['speed']
            return HttpResponse(status=503)
    except KeyError:
        pass


**_generate_mission_file(hangar):_**

This function help us to communicate with the IS environment. Replace the path where you have installed the activities of IS.
