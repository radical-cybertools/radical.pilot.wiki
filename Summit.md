# Porting RP to Summit

## Activities
* [[Meetings|Meetings Summit-dev]]
* [[Actions|https://github.com/radical-cybertools/radical.pilot/labels/topic%3Aresource%3Asummit]]
* [[Roadmap|Roadmap Summit-dev]]
* [[Guide|Guide Summit]]

## Capabilities

Legenda:
 - #CPU/pilot = number of CPU per pilot
 - #GPU/pilot = number of GPU per pilot
 - #Conc. CU/pilot = number of concurrent compute units per pilot
 - #Gen./pilot = number of generations per pilot
 - #core/CU = number of cores per compute unit
 - #GPU/CU = number of GPUs per compute unit
 - ram/CU = amount of ram per compute unit
 - CU = Compute Unit
 - \- = Not yet tested

| #core/pilot | #GPU/pilot | #Conc. CU/pilot | #Gen./pilot | #core/CU | #GPU/CU | #ram/CU |
|-------------|------------|-----------------|-------------|----------|---------|---------|
|        1024 |          - |            1024 |           4 |        1 |       0 |       - |

|                      | Max    | Reason | Ticket |
|----------------------|--------|--------|--------|
| #CPU/pilot           |  -     |        |        |
| #GPU/pilot           |  -     |        |        |
| #Conc. CU/pilot      |  1024  | # of available processes on the mom node |    yes |
| #Generations/pilot   |  -     |        |        |
| #Core/CU             |  -     |        |        |
| #GPU/CU              |  -     |        |        |
| #ram/CU              |  -     |        |        |
| error rate           |  1%    | jsrun  |    yes |

## Use Cases
* HPC Workflows: [[Seisflow|https://docs.google.com/document/d/1EjUKJxsNNISBwZ9IXERyiCAISKb25mEwjhyi1gePCDk/]]
* Arvind: [[Hyperspace|https://docs.google.com/document/d/195LgPfo5GsBte3Jd3hthVEJVLAm0EvF-5uKNtFxWjQw/]]

## Documentation

A collection of all the documentation relevant to the porting.

### Summit
* https://www.olcf.ornl.gov/for-users/system-user-guides/summit/
* [[issues]]

### Jsrun
* BSUB+jsrun: https://www.olcf.ornl.gov/for-users/system-user-guides/summit/running-jobs/
* jsrun Presentation (David Solt – IBM): [[slides|https://www.olcf.ornl.gov/wp-content/uploads/2018/03/Readiness_workshop_JSM.pdf]], [[recording|https://vimeo.com/262452638]]
* [[jsrun stress tests]]

### LSF
* LSF/jsrun examples: https://code.ornl.gov/t4p/Hello_jsrun