# Stand Alone Validation
During startup the stand alone validator will download FHIR implementation guide packages, calculate StructureDefinition (profile) snapshots and expand ValueSets. The downloaded resources, calculated snapshots and expanded ValueSets are stored in a file-system cache. After the cache has been populated the validator can be used offline. A description of all `DE_NETZWERK_UNIVERSITAETSMEDIZIN_RDP_VALIDATION_`... configuration options can be found on the [Configuration-Parameters-v1.0.0.0](
https://github.com/num-codex/codex-processes-ap1/wiki/Configuration-Parameters-v1.0.0.0#de_netzwerk_universitaetsmedizin_rdp_validation_package) page.


1. The validation tool requires **Java 17** to run
1. Unzip [codex-process-data-transfer-validator-1.0.0.0.zip (83MB)](https://github.com/num-codex/codex-processes-ap1/releases/download/v1.0.0.0/codex-process-data-transfer-validator-1.0.0.0.zip)
1. Edit the `application.properties` file to define the location of a DFN/GÉANT TCS client certificate and private-key to connect to the default terminology server.  
    Default files: `client_certificate.pem` and `client_private-key.pem` in execution folder.
1. Edit the `appplication.properties` file to specify a private-key password if the private-key is encrypted.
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