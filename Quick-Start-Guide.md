We will begin using a basic Cherrypy server:

    import cherrypy
    
    class Root(object):
        @cherrypy.expose
        def index(self):
            return "Hello World!"
    
    cherrypy.quickstart(Root(), '/')
       
       
CherrypyScheduler must be initialized and subscribed to Cherrypy's signals. Create a name for the SchedulerPlugin instance -- we'll use this later.

    scheduler_plugin = SchedulerPlugin(cherrypy.engine)
    scheduler_plugin.subscribe()
    
At this point we need to give it a task to run. For this example we are going to keep it simple.

    def my_task():
        logging.info('This was called by CherrypyScheduler')
        
    scheduler_plugin.ScheduledTask(8, 0, 86400, name='Log Task')
    
This creates a new ScheduledTask that will start at 8:00am and will be called once every day (86400 seconds in one day). I've given this task the name 'Log Task'. If you do not supply a name it will be given the same name as the function being called ('my_task' in this case).

Put it together and we have:

    import cherrypy
    import logging
    from cherrypyscheduler import SchedulerPlugin
    
    
    class Root(object):
        @cherrypy.expose
        def index(self):
            return "Hello World!"
    
    
    def my_task():
        logging.info('This was called by CherrypyScheduler')
        
        
    scheduler_plugin = SchedulerPlugin(cherrypy.engine)
    scheduler_plugin.ScheduledTask(8, 0, 86400, name='Log Task')   
    
    scheduler_plugin.subscribe()
    cherrypy.quickstart(Root(), '/')
    
    
This is all that is necesary to start a repeating task. For more options and documentation see the sidebar for [SchedulerPlugin](https://github.com/sawyersteven/CherrypyScheduler/wiki/SchedulerPlugin).