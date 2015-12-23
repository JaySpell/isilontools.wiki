Welcome to the isilontools wiki!

This is a work in progress, I'm a sysadmin not a programmer - forgive the mistakes...  I've gathered some of the code from various forums so can't take credit for all of the code.

Purpose of this initial code is to provide a webpage for quota modifications by a support center / helpdesk.    

IsilonTools provides a methodology for connecting to Isilon via the REST API -- this was taken from the EMC forums. 

Quotas get dumped to a set of json files on whatever schedule you would like (script to perform the dump is not included - just the methodology of dumping them) **isilon_Query_Quota** .  The files will be queried for the quota and then selected by support center personnel to increase.  Right now we have it set to statically increase by 100GB - code can easily accept input and increase by whatever amount is necessary.

The biggest missing piece of this repo is the secret.py file - which was setup as a configuration file for all the stuff I didn't want out on the internet (passwords - hostnames etc...).  This was structured based on what I had learned from using Java - in that the information was set and passed via functions back.

secret.py should look like the following in order for the code to function properly.
`
    '''
    Secret file used to store private
    info - vars pulled through
    function below
    ''''
    ISL_USER = 'username'
    ISL_PASS = 'strongpassword'
    APP_DIRECTORY = '/var/www/quota/'
    JSON_OUT = '/var/www/quota/dumpfiles/'
    LDAP_SRV = 'dc_ip_address'
    BASE_DN = 'OU=Groups,DC=name,DC=org'
    AUTH_GRP = 'Group Name'
    UPN = '@name.org'
    SERVER = "https://isilon_ip_address:8080"

    def get_username():
        global ISL_USER
        return ISL_USER

    def get_app_dir():
        global APP_DIRECTORY
        return APP_DIRECTORY

    def get_server():
        global SERVER
        return SERVER

    def get_password():
        global ISL_PASS
        return ISL_PASS

    def get_json_path():
        global JSON_OUT
        return JSON_OUT

    def get_ldap_srv():
        global LDAP_SRV
        return LDAP_SRV

    def get_base_dn():
        global BASE_DN
        return BASE_DN

    def get_auth_grp():
        global AUTH_GRP
        return AUTH_GRP

    def get_upn():
        global UPN
        return UPN
`