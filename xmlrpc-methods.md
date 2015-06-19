# xmlrpc methods
All the methods are returning an array containing 'success' (true|false) and a second element depending on the request.

## ping

### Description
Test if the server is alive.

### Params
No parameter required.

### Return
* (string) pong

## get_sim_users

### Description
Get all the system users having simulators on the machine.

### Params
* (string) password

### Return
* (array) sim_users

## get_sim_user

### Description
Get all the values for a specific user name.

### Params
* (string) password
* (string) username

### Return
* (array) sim_user

## get_sims_by_user

### Description
Get all the simulators for a specific user name.

### Params
* (string) password
* (string) username

### Return
* (array) sims

## get_sim

### Description
Get all the informations for a specific simulator.

### Params
* (string) password
* (string) sim_path

### Return
* (array) sim

## show_log

### Description
Get the last lines of a log file.

### Params
* (string) password
* (string) sim_path
* (string) log-type ("os" or "tx")
* (integer) lines (quantity of lines : default = 20)

### Return
* (string) log (base64 encoded)

## run_sim

### Description
Run | Stop | Kill a simulator.

### Params
* (string) password
* (string) sim_path
* (string) action ("run" or "stop" or "kill")

### Return
* (string)  run_sim

## os_save_oar

### Description
Save an oar of the specified region.

### Params
* (string) password
* (string) sim_path
* (string) region_name
* (array) parameters

### Return
Nothing (see success (true|false)

## os_load_oar

### Description
Load an oar of the specified region on the specified simulator.

### Params
* (string) password
* (string) sim_path
* (string) region_name
* (string) oar_path
* (array) parameters

### Return
Nothing (see success (true|false)

## delete_oar
Not implemented yet.

## os_save_iar

### Description
Save an iar of the specified user.

### Params
* (string) password
* (string) sim_path
* (array) parameters

### Return
Nothing (see success (true|false)

## os_load_iar

### Description
Load an iar of the specified user on the specified simulator.

### Params
* (string)password
* (string) sim_path
* (string) iar_path
* (array) parameters

### Return
Nothing (see success (true|false)

## delete_iar
Not implemented yet.