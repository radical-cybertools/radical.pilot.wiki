# Porting RP to Summit

## Activities
* [[Meetings|Meetings Summit-dev]]
* [[Actions|https://github.com/radical-cybertools/radical.pilot/labels/topic%3Aresource%3Asummit]]
* [[Roadmap|Roadmap Summit-dev]]
* [[Guide|Guide Summit]]

## Capabilities

Legenda:
 - #CPU/pilot = Number of CPU per pilot
 - #GPU/pilot = Number of GPU per pilot
 - CU = Compute Unit
 - \- = Not yet tested

| #CPU/pilot | #GPU/pilot | #concurrent CU/pilot | #generations/pilot | core/CU | GPU/CU | ram/CU | Errors |
|------------|------------|----------------------|--------------------|---------|--------|--------|--------|
|   4 * 1024 |          - |                 1024 |                  4 |       1 |      - |      - |     1% |

|                     | Limit  | Reason | Ticket |
|---------------------|--------|--------|--------|
| CPU/pilot           |  -/-   |        |        |
| GPU/pilot           |  -/-   |        |        |
| Concurrent CU/pilot |  ~1k   | # of available processes on the mom node |    yes |
| Generations/pilot   |  -/-   |        |        |
| Core/CU             |  -/-   |        |        |
| GPU/CU              |  -/-   |        |        |
| ram/CU              |  -/-   |        |        |
| error rate          |  ~1%   | jsrun  |    yes |

## Use Cases
* HPC Workflows: [[Seisflow|https://docs.google.com/document/d/1EjUKJxsNNISBwZ9IXERyiCAISKb25mEwjhyi1gePCDk/]]
* Arvind: [[Hyperspace|https://docs.google.com/document/d/195LgPfo5GsBte3Jd3hthVEJVLAm0EvF-5uKNtFxWjQw/]]

## Documentation

A collection of all the documentation relevant to the porting.

### Summit
* https://www.olcf.ornl.gov/for-users/system-user-guides/summit/

### Jsrun
* BSUB+jsrun: https://www.olcf.ornl.gov/for-users/system-user-guides/summit/running-jobs/
* jsrun Presentation (David Solt – IBM): [[slides|https://www.olcf.ornl.gov/wp-content/uploads/2018/03/Readiness_workshop_JSM.pdf]], [[recording|https://vimeo.com/262452638]]

### LSF
* LSF/jsrun examples: https://code.ornl.gov/t4p/Hello_jsrun