# Global

## Replace individual scripts with single execution interface

```sh
% java -jar winston.jar WWS wws.config
% java -jar winston.jar ImportEW
```

# WWS
### Replace legacy networking code 

[Issue #16](https://github.com/usgs/winston/issues/16)

- Legacy networking code leaks handlers causing server to become unresponsive.
- Current code ties a single database connection to a single handler, causing its database connection to be unavailable until data has been returned to the client.

### Implement DB connection pooling 

[Issue #17](https://github.com/usgs/winston/issues/17)

# ImportEW
### Filter waveforms before calculating heli table 

[Issue #20](https://githib.com/usgs/winston/issues/20)

Intent is to allow broadband and short period helicorders to appear similar.