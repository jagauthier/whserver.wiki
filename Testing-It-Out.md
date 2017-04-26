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

Edit `testing_webhook.py`

replace:  
`TOKEN = 'TOKEN HERE'`  
with:  
`TOKEN 'GGz90TO6YlUZcKehFH9MImKfI7U1LcME'`
(use your generated token)


Launch it:
`whserver.py -cf config/config-test.ini`   

Run the tester:
`test_webhook.py`

