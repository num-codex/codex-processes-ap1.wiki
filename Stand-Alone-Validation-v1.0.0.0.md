# Stand Alone Validation

ToDo additional config options (Cache location, Proxy server), description of behavior and result format.

1. The validation tool requires **Java 17** to run
1. Unzip [codex-process-data-transfer-validator-1.0.o.0.zip (83MB)](https://github.com/num-codex/codex-processes-ap1/releases/download/v1.0.0.0/codex-process-data-transfer-validator-1.0.0.0.zip)
1. Edit application.properties with location of DFN client certificate and private-key  
    Default: `client_certificate.pem` and `client_private-key.pem` in execution folder
1. Edit appplication.properties with private key password if private key is encrypted
1. Execute validation tool, provide filenames to single FHIR resources or bundles as `.json` or `.xml` files as parameters (1 or more, space separated)

Unix (one line):
```
java -cp lib/*:codex-process-data-transfer-1.0.0.0.jar 
  de.netzwerk_universitaetsmedizin.codex.processes.data_transfer.validation.ValidationMain <file ...>
```

Windows (one line):
```
java -cp lib/*;codex-process-data-transfer-1.0.0.0.jar 
  de.netzwerk_universitaetsmedizin.codex.processes.data_transfer.validation.ValidationMain <file ...>
```

The validation tool logs to `System.err` and writes validation results to `System.out`.