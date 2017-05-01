By enabling runtime statistics, the server will output fun information at the interval you specify.

    -rs RUNTIME_STATISTICS, --runtime-statistics RUNTIME_STATISTICS
                          Display usage statistics. Specified in minutes [env
                          var: WHSRV_RUNTIME_STATISTICS]


At the interval you've specified, the output will show:

    2017-04-26 14:15:41,176 [ print-stats][ process][   INFO] --- Runtime Statistics ---
    2017-04-26 14:15:41,176 [ print-stats][ process][   INFO] Success/Fails: [861576,0]
    2017-04-26 14:15:41,176 [ print-stats][ process][   INFO] Pokemon: 840018
    2017-04-26 14:15:41,176 [ print-stats][ process][   INFO] Pokestops 12698
    2017-04-26 14:15:41,177 [ print-stats][ process][   INFO] Gyms: 4997
    2017-04-26 14:15:41,177 [ print-stats][ process][   INFO] Gym details: 3829
    2017-04-26 14:15:41,177 [ print-stats][ process][   INFO] Ignored: 0
    2017-04-26 14:15:41,177 [ print-stats][ process][   INFO] Average requests per minute: 1883
    2017-04-26 14:15:41,177 [ print-stats][ process][   INFO] --- Requests by token assignment ---
    2017-04-26 14:15:41,177 [ print-stats][ process][   INFO] Dave: 72373
    2017-04-26 14:15:41,177 [ print-stats][ process][   INFO] Mike: 564575
    2017-04-26 14:15:41,177 [ print-stats][ process][   INFO] John: 224628
    2017-04-26 14:15:41,177 [  proc-stats][ process][   INFO] --- Queue Info (Max) ---
    2017-04-26 14:15:41,177 [  proc-stats][ process][   INFO] Process: 1
    2017-04-26 14:15:41,177 [  proc-stats][ process][   INFO] Stats  : 2
    2017-04-26 14:15:41,177 [  proc-stats][ process][   INFO] DB     : 38
    2017-04-26 14:15:41,177 [  proc-stats][ process][   INFO] WH     : 0


