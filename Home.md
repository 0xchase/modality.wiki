# r2angr wiki
## Command List
### Continue commands
 - mc (continue)
 - mcu <symbol | addr> (continue until address or symbol)
 - mcb (continue until branch)
### Exploration commands
 - me (explore using find/avoid comments)
 - meu <symbol | addr> (explore until address or symbol)
### Initialization commands
 - mi (initialize at entrypoint)
 - mif <symbol> (initialize at function)
 - mib <symbol | addr> (initialize blank state at address or symbol)