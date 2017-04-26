## Testing it out ##

Set up a config for a test database. (Make sure you give the user access to the DB)

`config/config-test.ini`

    db-type: mysql            
    db-host: localhost        
    db-name: rocketmap_testdb 
    db-user: rocketmapuser    
    db-pass: rocketmapuser  
    port: 6009
    db-threads: 2
    runtime-statistics: 1

Generate a token:  
`whserver.py -g Testing`  

    Generating authorization token for Testing
    Authorization token for Jason is: GGz90TO6YlUZcKehFH9MImKfI7U1LcME


Launch it:
`whserver.py -cf config/config-test.ini`   

Run the tester: 
`test_webhook.py -w http://hostname:port/GGz90TO6YlUZcKehFH9MImKfI7U1LcME -l "lat,long"`  

It worked? Now take a look at the options for fine tuning your test.

    Usage: test_webhook.py [options]

    Options:
      -h, --help            show this help message and exit
      -i ITERATIONS, --iterations=ITERATIONS
                            Iterations to process.
      -m MINUTES, --minutes=MINUTES
                            Minutes to run.
      -w WEBHOOK_URL, --webhook=WEBHOOK_URL
                            Webhook url
      -l LOCATION, --location=LOCATION
                            Location
      -v VARIANCE, --variance=VARIANCE
                            Location variance
      -d DELAY, --delay=DELAY
                            delay between sends

`Iterations` will loop through generating pokemon, pokestops, and gym data however many times you've specified.  
`Minutes` will end after the amount of minutes you specified in case you want to do a timed test, versus an iteration test.  If you want a timed test, make iterations very large.
`Delay` will pause between iterations (.05 s by default)  

With these options, combined with running the application multiple times will be able to create a substantial load for you to benchmark your capabilities.

