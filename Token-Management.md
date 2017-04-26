Report existing tokens in the database:  
`whserver.py -l`  

    --- Authorization keys: ---
    Token: 4RqROFkoEx37lmZUjGXQZcKdmf9fIhaE Assigned: John
    Token: 60RZGghzw4g58f01D55zeIHueZJyxnKL Assigned: Dave
    Token: ln4tpV3QGAU1y6McFvQrlSOXnFRb83Zs Assigned: Jimmy
    Token: vlYx6AxIy3YtsOjg4CnLISczgE3KZ1D6 Assigned: Mikey


Add a token:  
`whserver.py -g Jason`  

     Generating authorization token for Jason
     Authorization token for Jason is: GGz90TO6YlUZcKehFH9MImKfI7U1LcME

Remove a token:  
`whserver.py -r GGz90TO6YlUZcKehFH9MImKfI7U1LcME`

    Token revoked.


