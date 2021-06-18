# NUM CODEX Data Transfer Process

This repository contains the Data Transfer Process used in NUM CODEX to send data from a Data Integration Center (DIC), via the Gecco Transfer Hub (GTH), to the Central Research Repository (CRR). The infrastructure on which the process is based can be seen in the following figure. All organizations use the [Data Sharing Framework (DSF)](https://github.com/highmed/highmed-dsf) for deployment and execution of the process.

![NUM CODEX Data Transfer Overview](https://github.com/num-codex/codex-processes-ap1/wiki/resources/infrastructure.png)

## Detailed Process Description
The Data Transfer Process is composed of 4 different subprocesses:

![NUM CODEX Data Transfer process](https://github.com/num-codex/codex-processes-ap1/wiki/resources/process.png)

### Trigger Process
The **trigger process** can be used by a DIC to automatically trigger the data transfer to the CRR on a recurring basis. The trigger process is optional and can be switched on and off. It consists of the following tasks:

* Scan for new data or new patients every 24 hours
* Starts the **send process**, for each (new) patient with new data

#### Start Trigger Process
To start the **trigger process**, send [this](https://github.com/num-codex/codex-processes-ap1/blob/main/codex-process-data-transfer/src/test/resources/fhir/Task/TaskStartDataTrigger.xml) FHIR Task resource to the DIC DSF FHIR Endpoint:

* Replace the organization identifier.value `Test_DIC` for requestor and recipient with the identifier.value of your own DIC
* Set a UUID in the in input value **business-key**
* Use the optional input value **export-from** to set a date specifying what data is defined as 'new'; if this input value is not defined, every FHIR resource is regarded as new and triggers the send process

#### Stop Trigger Process
To stop the **trigger process**, send [this](https://github.com/num-codex/codex-processes-ap1/blob/main/codex-process-data-transfer/src/test/resources/fhir/Task/TaskStopDataTrigger.xml) FHIR Task resource to the DIC DSF FHIR Endpoint:

* Replace the organization identifier.value `Test_DIC` for requestor and recipient with the identifier.value of your own DIC
* Use the same UUID for the input value **business-key** as used in the FHIR Task resource to start the **trigger process**

### Send Process
The *send process* is used at a DIC to prepare and initiate data sendig of a specific patient, defined by his or her DIC pseudonym or the correspondig Bloom Filter, via the GTH to the CRR. This subprocess performs the following steps:

* Check patient consent to merge, use and transfer data to the CRR
* Optionally resolve a Bloom Filter for a *DIC pseudonym* at the federated Trusted Third Party (fTTP)
* Read, validate and create a transfer bundle from new data from the DIC FHIR repository
* Replace pseudonyms in the transfer bundle with placeholders and encrypt the transfer bundle asymmetrically with the CRR public key
* Provide the transfer bundle for the GTH

#### Start Send Process with DIC Pseudonym
To start the **send process** for a specific **DIC pseudonym**, send [this](https://github.com/num-codex/codex-processes-ap1/blob/main/codex-process-data-transfer/src/test/resources/fhir/Task/TaskStartDataSendWithIdentifierReference.xml) FHIR Task resource to the DIC DSF FHIR Endpoint:

* Replace the organization identifier.value `Test_DIC` for requestor and recipient with the identifier.value of your own DIC
* Set a logical reference in the input value **patient**
	* identifier.system: `http://www.netzwerk-universitaetsmedizin.de/sid/dic-pseudonym` 
	* identifier.value: `dic_foo/dic_pseudonym` (source/original)
* Use the input value **export-to** to specify a date until which new data should be extracted, this is usually the current date
* Use the optional input value **export-from** to set a date specifying the date of the last execution of the **data send** process, if this input value is not set, all data until **export-to** is regarded as new

#### Start Send Process with Patient Reference
To start the **send process** for a specific FHIR patient resource containing eather a **DIC pseudonym** or a **Bloom Filter**, send [this](https://github.com/num-codex/codex-processes-ap1/blob/main/codex-process-data-transfer/src/test/resources/fhir/Task/TaskStartDataSendWithAbsoluteReference.xml) FHIR Task resource to the DIC DSF FHIR Endpoint:

* Replace the organization identifier.value `Test_DIC` for requestor and recipient with the identifier.value of your own DIC
* Set an absolute literal reference in the input value **patient**
	* reference: `http://my.gecco.fhir.server/fhir/Patient/4`
* Use the input value **export-to** to specify a date until which new data should be extracted, this is usually the current date
* Use the optional input value **export-from** to set a date specifying the date of the last execution of the **data send** process; if this input value is not set, all data until **export-to** is regarded as new

The patient resource to which the absolute literal reference is referring to, should contain one of the following two identifiers:

* DIC pseudonym:
	* identifier.system: `http://www.netzwerk-universitaetsmedizin.de/sid/dic-pseudonym`
	* identifier.value: `dic_foo/dic_pseudonym` (source/original)
* Bloom Filter:
	* identifier.system: `http://www.netzwerk-universitaetsmedizin.de/sid/bloom-filter`
	* identifier.value: `J75gYl+RiKSsxeu33tixBEEtFGCZwIEsWIKgvESaluvpSGBte/S...` (Base64 encoded BloomFilter)

### Translate Process
The *translate process* is used at the GTH to resolve the **DIC pseudonym** with a **CODEX pseudonym** at the fTTP. This ensures that the CRR does not know from which DIC the transfered data originated. This subprocess consists of the following tasks:

* Download data in a transfer bundle from a DIZ
* Exchange the **DIC pseudonym** with the **CODEX pseudonym**
* Provide the transfer bundle for the CRR

### Receive Process
The *translate process* is used at the CRR to insert the transfered data into the central data repository. The folling steps are executed:

* Download data in a transfer bundle from the GTH
* Decrypt the transfer bundle
* Replace the pseudonym placeholders with the **CODEX pseudonym** 
* Insert data from the transfer bundle into the CRR FHIR repository

## Deployment & Configuration
The process can be deployed by dropping the process-plugin-jar into the the DSF BPE folder `/opt/bpe/app/process`.

The processes **translate** and **receive** are not needed in DIC.

All configurations, depending on the organization type, can be set in the file `/opt/bpe/app/conf/config.properties`. A detailed description of the configuration parameters can also be found in the [release notes](https://github.com/num-codex/codex-processes-ap1/releases).

#### DIC Configuration
**Prerequisite:**

* The [hapi-fhir-client-5.1.0.jar](https://repo1.maven.org/maven2/ca/uhn/hapi/fhir/hapi-fhir-client/5.1.0/hapi-fhir-client-5.1.0.jar) has to be installed as a regular DSF BPE plugin in the folder `/opt/bpe/app/plugin`.

**CRR public-key location (4096 Bit RSA PEM encoded file expected):**

* `de.netzwerk_universitaetsmedizin.codex.crr.publicKey` --> ask CRR for public-key
  
**DIC FHIR repository:**

* `de.netzwerk_universitaetsmedizin.codex.fhir.serverBase` (http...)
* `de.netzwerk_universitaetsmedizin.codex.fhir.username` (if needed)
* `de.netzwerk_universitaetsmedizin.codex.fhir.password` (if needed)
* `de.netzwerk_universitaetsmedizin.codex.fhir.bearerToken` (if needed)

If the DIC FHIR repository is not configured, the process generates demo data for testing purposes. This test data contains for each provided **DIC pseudonym** 1 FHIR Patient ressource, 1 FHIR Condition ressource and 1 FHIR Observation ressource.
  
**fTTP connection to resolve Bloom Filters (only needed if Patient resources in the DIC FHIR repository contain a Bloom Filter):**

Ask the fTTP for the needed values, certificates and key's.

* `de.netzwerk_universitaetsmedizin.codex.fttp.serverBase`(http...)
* `de.netzwerk_universitaetsmedizin.codex.fttp.trustStore` (PEM encoded file with one or more ca certificates)
* `de.netzwerk_universitaetsmedizin.codex.fttp.certificate` (PEM encoded file with single client certificate)
* `de.netzwerk_universitaetsmedizin.codex.fttp.privateKey` (PEM encoded, not encrypted key file)
* `de.netzwerk_universitaetsmedizin.codex.fttp.basicAuthUsername` (if second factor is not based on IP address)
* `de.netzwerk_universitaetsmedizin.codex.fttp.basicAuthPassword` (if second factor is not based on IP address)
* `de.netzwerk_universitaetsmedizin.codex.fttp.apiKey`
* `de.netzwerk_universitaetsmedizin.codex.fttp.target` (e.g. dic_heidelberg)

If the fTTP connection is not configured and the process finds a **Bloom Filter** in a FHIR Patient ressource, a demo **DIC pseudonym** with the value `source2/original2` is generated and used.

**Internet access via corporate proxy server:**
  
* `org.highmed.dsf.bpe.fhir.remote.webservice.proxy.schemeHostPort` (if needed, http...)
* `org.highmed.dsf.bpe.fhir.remote.webservice.proxy.username` (if needed)
* `org.highmed.dsf.bpe.fhir.remote.webservice.proxy.password` (if needed)

**Local consent provider:**

* _No implementation yet._

**Process exclude config:**

* `org.highmed.dsf.bpe.process.excluded=dataTranslate/<version>,dataReceive/<version>`

#### GTH Configuration
**fTTP connection to resolve CODEX pseudonyms based on DIC pseudonyms:**

* `de.netzwerk_universitaetsmedizin.codex.fttp.serverBase` (http...)
* `de.netzwerk_universitaetsmedizin.codex.fttp.trustStore` (PEM encoded file with one or more ca certificates)
* `de.netzwerk_universitaetsmedizin.codex.fttp.certificate` (PEM encoded file with single client certificate)
* `de.netzwerk_universitaetsmedizin.codex.fttp.privateKey` (PEM encoded, not encrypted key file)
* `de.netzwerk_universitaetsmedizin.codex.fttp.basicAuthUsername` (if second factor is not based on IP address)
* `de.netzwerk_universitaetsmedizin.codex.fttp.basicAuthPassword` (if second factor is not based on IP address)
* `de.netzwerk_universitaetsmedizin.codex.fttp.apiKey`

**Process exclude config:**

* `org.highmed.dsf.bpe.process.excluded=dataTrigger/<version>,dataSend/<version>,dataReceive/<version>`

#### CRR Configuration
**Prerequisite:**

* The [hapi-fhir-client-5.1.0.jar](https://repo1.maven.org/maven2/ca/uhn/hapi/fhir/hapi-fhir-client/5.1.0/hapi-fhir-client-5.1.0.jar) has to be installed as a regular DSF BPE plugin in the folder `/opt/bpe/app/plugin`.

**CRR private-key location (4096 Bit RSA PEM encoded, not encrypted file expected:**

* `de.netzwerk_universitaetsmedizin.codex.crr.privateKey`

Generate a key-pair using:
 
* `openssl genrsa -out keypair.pem 4096`
* `openssl rsa -in keypair.pem -pubout -out crr_public-key.pem`
* `openssl pkcs8 -topk8 -inform PEM -outform PEM -nocrypt -in keypair.pem -out crr_private-key.pem`

**CRR FHIR repository:**

* `de.netzwerk_universitaetsmedizin.codex.fhir.serverBase` (http...)
* `de.netzwerk_universitaetsmedizin.codex.fhir.username` (if needed)
* `de.netzwerk_universitaetsmedizin.codex.fhir.password` (if needed)
* `de.netzwerk_universitaetsmedizin.codex.fhir.bearerToken` (if needed)


**Process exclude config:**

* `org.highmed.dsf.bpe.process.excluded=dataTrigger/<version>,dataSend/<version>,dataTranslate/<version>`

## Test Data
There exist two transaction FHIR Bundles with test data that can be used in the DIC FHIR repository for testing purposes:

* A transaction Bundle containing demo data based on a FHIR Patient ressource with a **Bloom Filter** identifier can be found [here](https://github.com/num-codex/codex-processes-ap1/blob/main/codex-process-data-transfer/src/test/resources/fhir/Bundle/dic_fhir_store_demo_bf.json)
* A transaction Bundle containing demo data based on a FHIR Patient ressource with a **DIC pseudonym** identifier can be found [here](https://github.com/num-codex/codex-processes-ap1/blob/main/codex-process-data-transfer/src/test/resources/fhir/Bundle/dic_fhir_store_demo_psn.json)

