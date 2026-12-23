Meeting Notes

# 2016-12-23

(Barrett, McGarry)

* Pipeline
  - Plan
  - Implementation

# 2026-12-09

(Barrett, McGarry, Tiede)

* Data Formats
  - FITSFiles.jl nearing v0.9.0 release

* Internal Data Structures

* NSF MSP Proposal
  - VLASS test

# 2026-11-25

(Barrett, McGarry, Tiede)

* Data Formats
  - FITSFiles improvements in development
    - Next release intended to be much more complete
  - MeasurementSets PRs (convert to issues)
    - Problems with LOFAR data
    - Problems with old VLA data intents

* Internal Data Structures
  - Base initial data structure on XRadio format
  - Use multiple formats, if necessary

* VLA Pipeline and Simulation
  - Goal is to keep interface and design as simple as possible
    - May not fully apply to VLBI data

* NSF MSP Proposal
  - NRAO is interested
  - Project plan and Gantt chart
  - Submission date to be specified (nominal date: Feb 15)

# 2026-10-14

(Barrett, McGarry)

* Data Format
  - MSv2
    - Sweeps nearly complete
  - XRadio
    - Continued developement

* Internal Data Structure
  - Still discussing best desing
  - Parametric structures for different functionality a possibility

* VLA Simulation Pipeline
  - Continued development of multiscale, multifrequency CLEAN
  - Mosaicking development

# 2026-09-30

(Barrett, McGarry, Tiede)

* Data Format
  - MSv2
    - Sweep of all files nearly complete
    - Massive test suite as a result of sweeps
    - Several bugs found in Casacore and divergent behaviour
  - XRadio
    - Comparison/sweep with Zarr/Xarray version
  - UFVITS
    - FITSFiles improvements should begin soon

* Internal Data Structure
  - Implementation should begin soon

* VLA Simulation Pipeline
  - simulate data
  - output to UVFITS
  - run pipeline
  - compare CLEAN and Comrade

* NSF Proposal
  - Initiate proposal
  - Use Visfit proposal from 3 years ago as basis
  - As a final product, generate VLASS Stokes images 

# 2026-09-16

(Barrett, McGarry)

* Data file access
  - MSv2 package
    - Still under development
    - Tables & IO have been checked for bug and missing features, needs one more pass
    - Data-managers need checking for bugs & features
    - TaQL, functions, measures have been partially checked for bugs & features
    - Should the package be split into multiple associated packages, e.g., tables, IO, and data-managers in one package, TaQl in another, etc.?

* Internal data structures
  - A comparison of the various data format data structures has been performed and add to the Wiki
  - A draft set of data structures needs to be implemented based on the above comparison

* VLA simulation pipeline
  - Assumes no RFI and no delays
  - Implementing polarization calibration
  - Ability to use multiple image processing algorithms, e.g., Hogbom, Comrade, etc.

# 2026-09-02

(Barrett, McGarry, Tiede)

* Data file access
  - SDM package, initial implementation
    - SDMDataSet fields
    - ArrayTime, Interval, generic implementations needed
  - MSv2 package, initial implementation being developed
  - MSv4 package, future implementation
  - UVFITS interface, future implementation

* Internal Data Structures
  - Data structures (types), required fields common to SDM, MSv2, MSv4, UVFITS tables
  - Optional data format fields for specific table formats
    - E.g., SDM tags and entities
  - Generic constructors needed
  - Specific 

* Simulator
  - Table constructors needed
  - Observatories, initial set, e.g., VLA, ALMA, ...
  - Internal data structures, basic set needed

* Calibration Results
  - How to propagate to other tasks
  - What to propagate.
    - Delays, fluxes, etc.

# 2026-08-29

(Barrett, McGarry, Tiede, Samaroo)

* VC-Z theorem
  - Consider using Geometric Algebra (GA) derivation of Van Cittert-Zernicke theorem
  - Benefits: enables polarization, non-coplanar antennas, linear & circular feeds, wide-fields, & non-Euclidean geometries

* Simulator
  - Implement initial simulator based on the Python argosim package

* Dagger
  - What improvements are necessary for AURIS performance
  - AURIS internal data structure (4D array: polarization, frequency, time, baseline)

# 2026-08-05

(Barrett, McGarry, Tiede)

* News
  - SDM is meant for data storage, MS2 is meant for data access. Hence, MS4 is meant for data access. (Eric Villard, ALMA -> ESO)
  - Image analysis apps: Comrade vs Resolve vs ...

* Tasks
  - Simulator
  - SDM accessor
  - Modularize pipeline

# 2026-07-22

(Barrett, McGarry, Tiede)

* Prototype pipeline development

* Tasks
  - Implement simulator
  - Implement SDM accessor
  - Implement per baseline functionality


# 2026-07-08

(Barrett, McGarry, Tiede)

* Implementation
  - Pushed branches
    - Draft internal data structures
    - SDM reader
      - uses 16-bit floats & memory-mapping 
    - Sum threshold weighting
  - Request review of branches
  - Discussed McGarry initial implementation
    - Showed comparison between CASA and initial AURIS
    - Resulting processing time ~20 minutes
  - Discussed next steps
    - Improving SDM reader
    - Developing a fringe fitting
    - VEGOS implementation
      - Tiede to work on VEGOS implementation
* Future considerations
  - Use of flux & phase calibrators of contemporaneous VLA SBs to calibrate polarization
* Discussed coding style

# 2026-06-24

(Barrett, McGarry)

* Implementation Plan
  - Push various branches
    - Internal data structures
    - SDM reader
    - Sum threshold weighting

# 2026-06-10

(Paul Barrett, James McGarry, Paul Tiede)

* RFI status

* File format status
  - MSv2
  - SDM
  - UVFits
  - What off-the-shelf packages are available

* Software framework
  - Strawman sketch
  - Data structures (necessary, optional)
  - Flagging/weighting (sum threshold)
  - Filtering: time, frequency, baseline, etc.
  - Fringe fitting
  - Calibration (flux & polarization standards, weather, etc.)
  - Visualisation
  - Supported observatories (listed in order of priority)

# 2026-05-27

(Paul Barrett, James McGarry, Paul Tiede)

* RFI update

* Data structures update

* File formats update


# 2026-06-13

(Paul Barrett, James McGarry, Paul Tiede)

* RFI
  - Bezier curves with good-and-bad model
  - bicubic subdivision scheme with good-and-bad model
  - Kobbelt subdivision scheme
  - Catmull-Clark subdivision scheme
  - LOWESS algorithm

* CASA Tables module/package
  - update

# 2026-05-29

(Paul Barrett, James McGarry, Chris Everett, Paul Tiede)

* RFI
  - Update

* CASA Tables module/package
  - Initial implementation
  - Motivation
    - Performance issues with C++ version
    - Half-precision floats to reduce memory footprint
  - Comments on C++ implementation

* FITSFiles
  - Data slicing or chunk PR

* bfloat16 or float16
  - bfloat16 has reduced precision, but larger range that float16
  - float16 appears adequate for most radio data situations

* AURIS.jl Package structure
  - Start with modules and separate into packages if necessary

* Internal Data Structures
  - Provide outline of internal data structures, particularly the correlated data
  - Suggested N-dimensional array data structure (indices from left (nearest) to right (furthest))
    
    - 4-dimensional: correlated-data, frequency, baseline-time, polarization (MS v2 structure)
    - 5-dimensional: correlated-data, frequency, baseline, time, polarization (MS v4 structure)

# 2026-04-15

(Paul Barrett, James McGarry)

* RFI
  - Update

* Internal Data Structures
  - F: number of frequencies; B: number of SPW-baselines-integrations; P: number of polarizations
  - dimensions of frequency: F x B x 1
  - dimensions of UVW: 1 x B x 3
  - dimensions of data & weights: F x B x P

* Half Precision Floats
  - Visibility fitting using Float16 and Float32
  - Precision is consistent to 4 significant digits
  - Noticeably faster
  - Recommend as default for VLA and others

# 2026-04-01

(Paul Barrett, James McGarry, David McMahon, Paul Tiede)

* RFI
  - Update

* Internal Data Structures
  - Initial implementation of UVdata, the correlated data type
    - fields: time, baseline, uvw, frequencies, correlated data, weights
    - dimensions of correlated data and weights: (frequency, polarization, time)
  - UV FITS files
    - FITSFiles.jl does not return data in the UVdata type specification
    - consider implementing a variation of Random Groups that returns data as UVdata type with specified dimensions

* File Formats
  - FITSFiles.jl for uvfits files
  - Casacore.jl for Measurement Sets/Tables files
  - SDMFiles.jl (?) for Science Data Model files

# 2026-03-18

(Paul Barrett, James McGarry)

* RFI
  - status update
  - investigate 1D splines optimization (Paul)
  - 2d spline progress (James)

* Internal Data Structures
  - brief discussion about access the BLOB data in an XML file

# 2026-03-04

(Paul Barrett, James McGarry, Paul Tiede)

* RFI
  - Status update

* Fringe Fitting
  - Status update

# 2026-02-18

(Paul Barrett, James McGarry, Will Golay)

* Internal Data Structures
  - Some progress

* RFI
  - Some progress
  - Will be pushed to repo soon

* Claude code
  - Convert AIPS to Julia

# 2026-02-04

(Paul Barrett, Will Golay)

* CASA Pipeline
  - Does not automatically calibrate linear polarization
  - Requires modifying pipeline to add calibration step
* Casacore.jl
  - Casacore.jl v0.4.0
  - builds on Julia 1.10-1.12
* Internal Data Structures
  - Suggest using ASDM format for an initial design
  - Not MSv2
* Data Format Packages
  - ASDM
    - XML-based format with BLOBs
    - Better documented
    - More efficient in terms of memory and performance 
  - MSv2
    - Requested documentation on how to parse MSv2 metadata# 2026/01/21

# 2026-01-28

(Paul Barrett, James McGarry, Paul Tiede)

* RFI Filtering
  - Some progress
* Mixed polarization formats
  - ngVLA feeds will be linear for wide bandpass

# 2026-01-07

(Paul Barrett, James McGarry, Paul Tiede)

# 2025-12-10

(Paul Barrett, James McGarry, Paul Tiede)

* RFI status and discussion
  - Sparse smooth spline fitting with the good-and-bad model
* casascore_jll build issues
  - Support for latest version needed
* Hexbin discussion
  - Conversion of Python code to Julia
* The need for collaboration

# 2025-11-24

(Paul Barrett, ...)

* RFI status and discussion

# 2025-10-29

(Paul Barrett, Will Golay, James McGarry, …)

1. Project status
* RFI
* Fringe fitting
2. Status of repository
* Potential projects
* File formats
* Complete MS v2 wrapper
* MS v4 implementation
* ASDM implementation
* Visibility simulator

# 2025-10-15

(Paul Barrett, Andy Sargent, James McGarry)

1. Initial functionality
* RFI filtering (Paul B, James McG)
* Fringe fitting (Paul T. Andy S.)
2. Repository name
* AURIS (Astronomical Utility for Radio Interferometry and Single dish)
  Voting: AURIS 3, RADIOS 1
* Will create repository at JuliaAstro github

# 2025-10-01

(Paul Barrett, Paul Tiede)

1. EHT Data Format discussion
* Support multiple formats: initially, UVFITS, FITS-IDI, MSv2, MSv4, ASDF
* Add other formats as needed
* Use a parallel data access format
  e.g., ASDF, schema needed, based on EHT Data Format
* Most metadata can be held in memory
* UV data stored on disk as a struct of arrays
* Separate polarization channels with weights
  * Weights
  * Statistical weights
  * Flagging weights
2. Initial functionality
* RFI filtering (lead Paul B)
* Fringe fitting (lead Paul T)

# 2025-09-17

(Paul Barrett, Paul Tiede, Will Golay, James McGarry, …)

1. Data Formats:
  * UV-FITS
  * MS v2
  * MS v4
  * FITS-IDI: https://www.aips.nrao.edu/FITS-IDI.html
  * Mark4
  * UV-HDF v5
  * ASDM
  * HDF5 CHIME also has our own HDF5 visibility container (lol), and we recently decided to deprioritize zarr-based formats in favor of the HDF5 format. 
  * GUPPI
  * FilterBank
  * DIFX file format

2. Multiple data format depending type of analysis

3. Internal Data Structures
* Multiple internal data structures

4. Action Items
* Prioritize Data Formats, e.g., UV-FITS, MS v2, MS v4, etc.
* Investigate and suggest implementations of internal data structures

# 2025-09-03

1. Introductions
  * Attendee introductions

2. Documents discussion
