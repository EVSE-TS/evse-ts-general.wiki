# Regular Call

* Every Friday 10:00-11:00 CET
* Place: https://appear.in/evse-ts

## Meeting minutes
***
### 2018-10-19

 * Software should be completely Plug-In based
   - list of meter values validation (alignment, sequence checks)
   - tarriff validation
   - other analysis
   - visualization
 * meter manufacturer should deliver meters together with a Plug-In for "list of meter values validation" to get the certification
   - the Plug-In could be closed source (proprietary)
 * existing data format will be used as base for enhancements:
   - allow an array of meter values
   - add tarriff information
   - meta information
 * next steps:
   - define data format for input file (data to validate)
   - define Plug-In API in general
   - define Plug-In API for single extension points
   - define workflow for Plug-In "list of meter values validation"
   - define workflow for Plug-In "tarriff validation"

***
***
### 2018-10-12

 * PTB software review only on base of compiled sw and documentation, no code review needed.
 * Optional tariff information needs to be embedded into the data format to validate (complex) tariffs in the future.
 * Optional a list of public keys + meta data (valid from, valid to, signed by) need to be embedded into the data format. Must allow to model a public key infrastructure.
 * Optional signature of the entire data set (multiple signed meter values + meta data) via a CPO public key.
 * Goal: manufacturer-dependent code separated in independent modules: stateless, single-value signature validation; overall validation, tariff check and visualization in common framework.
 * We do not need a dedicated API for backends as the software module can be integrated directly.
 * Next steps:
   - Define API for signature-validation-modules @ahzf
   - Define input data format @simonschllng
   - Define software and format version concept

***
### Technical Kick-off Workshop

 * Doodle: https://doodle.com/poll/wti74v9k36vyf6ty