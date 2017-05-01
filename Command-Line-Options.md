## Command line options ##

As I mentioned, this is very similiar to RocketMap. If you're familiar with those, you will be familiar with these.

    usage: whserver.py [-h] [-cf CONFIG] [-H HOST] [-P PORT] [--db-type DB_TYPE]
                       [-cd] [--db-name DB_NAME] [--db-user DB_USER]
                       [--db-pass DB_PASS] [--db-host DB_HOST] [--db-port DB_PORT]
                       [--db-max_connections DB_MAX_CONNECTIONS]
                       [--db-threads DB_THREADS] [-g GENERATE]
                       [-ig IGNORE_POKEMON] [-l] [-np] [-nk] [-ng] [-ngd]
                       [-rs RUNTIME_STATISTICS] [-pd PURGE_DATA]
                       [-pi POKEMON_INSERTS] [--process-threads PROCESS_THREADS]
                       [-r REVOKE] [-wh WEBHOOKS]
                       [-whr WH_RETRIES] [-whbf WH_BACKOFF_FACTOR]
                       [--wh-threads WH_THREADS] [-whc WH_CONCURRENCY]
                       [-wht WH_TIMEOUT] [-whlfu WH_LFU_SIZE] [-v [filename.log]]

    Args that start with '--' (eg. -H) can also be set in a config file
    (./config/config.ini or specified via -cf). The
    recognized syntax for setting (key, value) pairs is based on the INI and YAML
    formats (e.g. key=value or foo=TRUE). For full documentation of the
    differences from the standards please refer to the ConfigArgParse
    documentation. If an arg is specified in more than one place, then commandline
    values override environment variables which override config file values which
    override defaults.

    optional arguments:
      -h, --help            show this help message and exit [env var: WHSRV_HELP]
      -cf CONFIG, --config CONFIG
                            Set configuration file
      -H HOST, --host HOST  Set web server listening host. default = 0.0.0.0 [env
                            var: WHSRV_HOST]
      -P PORT, --port PORT  Set web server listening port. default=5001 [env var:
                            WHSRV_PORT]
      --db-type DB_TYPE     Type of database to be used (default: mysql). [env
                            var: WHSRV_DB_TYPE]
      -cd, --clear-db       Clear the database tables, and recreate. Does not
                            delete the authorizations. [env var: WHSRV_CLEAR_DB]
      --db-name DB_NAME     Name of the database to be used. [env var:
                            WHSRV_DB_NAME]
      --db-user DB_USER     Username for the database. [env var: WHSRV_DB_USER]
      --db-pass DB_PASS     Password for the database. [env var: WHSRV_DB_PASS]
      --db-host DB_HOST     IP or hostname for the database. [env var:
                            WHSRV_DB_HOST]
      --db-port DB_PORT     Port for the database. [env var: WHSRV_DB_PORT]
      --db-max_connections DB_MAX_CONNECTIONS
                            Max connections (per thread) for the database. default
                            = 5 [env var: WHSRV_DB_MAX_CONNECTIONS]
      --db-threads DB_THREADS
                            Number of db threads; increase if the db queue falls
                            behind. [env var: WHSRV_DB_THREADS]
      -g GENERATE, --generate GENERATE
                            Generate an authorization token. An identifying string
                            is required. [env var: WHSRV_GENERATE]
      -ig IGNORE_POKEMON, --ignore-pokemon IGNORE_POKEMON
                            List of Pokemon to ignore when received. [env var:
                            WHSRV_IGNORE_POKEMON]
      -l, --list            List authorization tokes. [env var: WHSRV_LIST]
      -np, --no-pokemon     Pokemon will not be stored in the database. [env var:
                            WHSRV_NO_POKEMON]
      -nk, --no-pokestops   Pokestops will not be stored in the database. [env
                            var: WHSRV_NO_POKESTOPS]
      -ng, --no-gyms        Gyms will not be stored in the database. [env var:
                            WHSRV_NO_GYMS]
      -ngd, --no-gymdetail  Gym detail will not be stored in the database. [env
                            var: WHSRV_NO_GYMDETAIL]
      -rs RUNTIME_STATISTICS, --runtime-statistics RUNTIME_STATISTICS
                            Display usage statistics. Specified in minutes [env
                            var: WHSRV_RUNTIME_STATISTICS]
      -pd PURGE_DATA, --purge-data PURGE_DATA
                            Clear Pokemon from database this many hours after they
                            disappear (0 to disable). [env var: WHSRV_PURGE_DATA]
      -pi POKEMON_INSERTS, --pokemon-inserts POKEMON_INSERTS
                            Number of pokemon to commit to the DB at once. Bulk
                            inserts are faster than singles. [env var:
                            WHSRV_POKEMON_INSERTS]
      --process-threads PROCESS_THREADS
                            Number of main workers threads; increase if the queue
                            falls behind. [env var: WHSRV_PROCESS_THREADS]
      -r REVOKE, --revoke REVOKE
                            Revoke an authorization token. An identifying string
                            is required. [env var: WHSRV_REVOKE]
      -wh WEBHOOKS, --webhook WEBHOOKS
                            Define URL(s) to POST webhook information to. [env
                            var: WHSRV_WEBHOOK]
      -whr WH_RETRIES, --wh-retries WH_RETRIES
                            Number of times to retry sending webhook data on
                            failure. [env var: WHSRV_WH_RETRIES]
      -whbf WH_BACKOFF_FACTOR, --wh-backoff-factor WH_BACKOFF_FACTOR
                            Factor (in seconds) by which the delay until next
                            retry will increase. [env var:
                            WHSRV_WH_BACKOFF_FACTOR]
      --wh-threads WH_THREADS
                            Number of webhook threads; increase if the webhook
                            queue falls behind. [env var: WHSRV_WH_THREADS]
      -whc WH_CONCURRENCY, --wh-concurrency WH_CONCURRENCY
                            Async requests pool size. [env var:
                            WHSRV_WH_CONCURRENCY]
      -wht WH_TIMEOUT, --wh-timeout WH_TIMEOUT
                            Timeout (in seconds) for webhook requests. [env var:
                            WHSRV_WH_TIMEOUT]
      -whlfu WH_LFU_SIZE, --wh-lfu-size WH_LFU_SIZE
                            Webhook LFU cache max size. [env var:
                            WHSRV_WH_LFU_SIZE]
      -v [filename.log], --verbose [filename.log]
                            Show debug messages. Optionally specify file to log
                            to. [env var: WHSRV_VERBOSE]