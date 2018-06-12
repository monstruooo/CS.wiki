Running command from CLI
```
influx -database chronos -execute show databases
```
Host names in records of the last day

```
cmd='SHOW TAG VALUES FROM system WITH KEY=host WHERE time > now() - 1d'
influx -database chronos -execute "$cmd"
```
