## Testing it out ##

Set up a config.ini for a test database. (Make sure you give the user access to the DB)

`config/config-dev.ini`

    db-type: mysql            
    db-host: localhost        
    db-name: rocketmap_testdb 
    db-user: rocketmapuser    
    db-pass: rocketmapuser  

    db-threads: 2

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



