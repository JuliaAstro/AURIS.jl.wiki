# Radio Interferometry Data Formats: A Structural Comparison

**Formats covered:** CASA/AIPS++ MeasurementSet v2 (MS2), the new Xarray-based MeasurementSet v4 (MS4 / XRADIO), the NRAO/ALMA Science Data Model (ASDM/SDM), and the classical UVFITS / FITS-IDI convention pair.

This document (1) summarizes the design of each format, (2) defines a common conceptual data model, and (3) gives field-by-field "record" comparisons showing which quantities are shared across formats (just renamed) versus unique to one format.

---

## 1. Format Overviews

| | **MS v2** | **MS v4** | **ASDM / SDM** | **UVFITS / FITS-IDI** |
|---|---|---|---|---|
| Origin / steward | AIPS++/CASA, Kemball & Wieringa 2000 (Casacore Note 229) | NRAO/SKAO, XRADIO project, schema v4.0.0 (2024–2025) | ALMA/EVLA joint Science Data Model, NRAO/ESO/NRC | AIPS (Greisen), FITS-IDI (Diamond/Flatters/Greisen, AIPS Memo 114r) |
| Underlying container | Casacore "Table" (binary column-store, one directory per table) | Zarr / NetCDF n-dimensional arrays wrapped by `xarray.Dataset`/`DataTree` | Set of XML documents + binary "BDF" attachments (row-based) | FITS binary tables (FITS-IDI) or FITS random-groups primary HDU (UVFITS) |
| Fundamental unit | A table **row** = one baseline/antenna at one time/frequency/polarization setup | An n-D **array element**, indexed by labeled dimensions (`time`, `baseline_id`, `frequency`, `polarization`) | An XML **row element** referencing other tables by integer/string IDs | A FITS **group** (UVFITS) or **table row** (FITS-IDI) |
| Indexing style | Integer row-number IDs (0-based) into subtables | Descriptive string labels (`antenna_name`, `field_name`) rather than numeric IDs | Randomly-generated string UUID-like `Tag` identifiers (e.g. `Antenna_3`) | Small positive integers (antenna no., source ID, freq ID); baseline packed as `256*ant1+ant2` |
| Primary use case | On-disk working format for CASA calibration/imaging (post-correlator) | Cloud/HPC-friendly, self-describing analysis format; successor to MS2 | Raw/native archival format written directly by the ALMA/VLA correlator/observatory control system | Legacy interchange/archival format; FITS-IDI = correlator output convention (esp. VLBI); UVFITS = AIPS-native post-processing format |
| Data model philosophy | Relational (main table + ~20 keyed subtables), not fully normalized for speed | Self-contained "datasets of datasets" (`ms_xdt` + sub-`xds` in attrs); no MS-wide row concept | Fully normalized relational/object model with an explicit UML class diagram and referencing hierarchy | Flat/columnar; either "random groups" (UVFITS) or independent binary tables linked by ID (FITS-IDI) |
| Status | Legacy/current CASA production format | Emerging replacement; not backward compatible with MS2/MS3 | Native ALMA/VLA delivery format, converted to MS2 by `importasdm` | Legacy; still used for VLBI correlator output (FITS-IDI) and AIPS interchange (UVFITS) |

**Lineage:** ASDM feeds MS2 (via the `importasdm` filler) → MS2 is being superseded by MS4 (via `convert_msv2_to_processing_set`, not a direct ASDM→MS4 path yet). UVFITS/FITS-IDI are independent siblings from the AIPS lineage that interoperate with MS2 via import/export tasks (`importuvfits`, `importfitsidi`, `exportuvfits`).

---

## 2. Common Conceptual Data Model

Despite different container technologies, all four formats decompose an interferometric (or single-dish) observation into the same underlying physical entities. The table below is the "Rosetta stone" mapping the conceptual entity to its home record/table in each format.

| Conceptual entity | MS v2 | MS v4 | ASDM/SDM | UVFITS / FITS-IDI |
|---|---|---|---|---|
| Correlated data (visibility/spectrum) | `MAIN` table: `DATA`/`FLOAT_DATA` | `correlated_xds`: `VISIBILITY` / `SPECTRUM` | `Main` table → binary data (BDF/BLOB) via `dataOid` | UVFITS: primary HDU random-group array; FITS-IDI: `UV_DATA` table, `FLUX` column |
| Baseline/antenna geometry | `ANTENNA` | `antenna_xds` | `Antenna`, `Station` | `ARRAY_GEOMETRY` (FITS-IDI) / `AIPS AN` (UVFITS) |
| Spectral window setup | `SPECTRAL_WINDOW` + `DATA_DESCRIPTION` | `frequency` coordinate on `correlated_xds` | `SpectralWindow`, `DataDescription` | `FREQUENCY` (FITS-IDI) / `AIPS FQ` (UVFITS) |
| Polarization setup | `POLARIZATION` | `polarization` coordinate | `Polarization` | `STOKES` axis + header keywords (no dedicated table) |
| Field / pointing center | `FIELD` | `field_and_source_xds` | `Field` | `SOURCE` table RA/Dec fields (FITS-IDI) / `AIPS SU` |
| Source properties / ephemeris | `SOURCE`, `EPHEMERIS` (external) | `field_and_source_xds` (incl. `FieldSourceEphemerisXds`) | `Source`, `Ephemeris` | `SOURCE` (FITS-IDI) / `AIPS SU` |
| Feed / receptor properties | `FEED` | folded into `antenna_xds` | `Feed`, `Receiver` | `ANTENNA` table POLTYA/POLTYB (FITS-IDI) |
| Antenna pointing (time-series) | `POINTING` | `pointing_xds` | `Pointing`, `PointingModel` | not represented |
| Weather | `WEATHER` | `weather_xds` | `Weather` | `WEATHER` (FITS-IDI); absent in UVFITS |
| System temperature / calibration | `SYSCAL` | `system_calibration_xds` | `CalDevice`, `CalData`, `CalReduction` | `SYSTEM_TEMPERATURE` (FITS-IDI) |
| Gain curves | none (goes to CASA cal tables) | `gain_curve_xds` | `GainTracking`, `FocusModel` | `GAIN_CURVE` (FITS-IDI) |
| Phase/pulse calibration | none | `phase_calibration_xds` | (correlator-specific) | `PHASE-CAL` (FITS-IDI) |
| Processor / backend description | `PROCESSOR` | `processor_info` dict | `Processor`, `CorrelatorMode`, `AlmaCorrelatorMode` | `CORRELAT` header keyword only |
| Observation/project metadata | `OBSERVATION` | `observation_info` dict | `ExecBlock`, `SBSummary` | header keywords `TELESCOP`, `OBSERVER`, `DATE-OBS` |
| Scan/subscan structure | `SCAN_NUMBER` column (no table in MS2 core) | `scan_name` coordinate | `Scan`, `Subscan` | not represented (AIPS derives scans post hoc) |
| State / observing-mode intent | `STATE` | absorbed into `observation_info`/scan intents | `State` | not represented |
| Flag commands | `FLAG_CMD`, `FLAG`/`FLAG_ROW`/`FLAG_CATEGORY` columns | `FLAG` data variable + bit-field `flag_bits` | `Flag` | `FLAG` (FITS-IDI); UVFITS uses AIPS `FG` table externally |
| Doppler/velocity tracking | `DOPPLER`, `FREQ_OFFSET` | folded into frequency/field-source metadata | `Doppler`, `FreqOffset` | `VELTYP`/`VELDEF`/`RESTFREQ` in `SOURCE` table |
| Interferometer/correlator model | (VLBI-specific correlator subtable family) | (future work: "interferometer model dataset") | (CalData/CalReduction + correlator tables) | `INTERFEROMETER_MODEL` (FITS-IDI) |
| History/provenance | `HISTORY` | `creator`/`creation_date` attrs | (ExecBlock/annotation) | `HISTORY` header cards |

---

## 3. Record-Level Data Structures

Below, each core entity is expressed as a language-agnostic "record" (struct) per format, followed by a **field-alignment table** flagging fields as **Common** (semantically equivalent across ≥3 formats), **Partial** (present in 2 formats or renamed/restructured), or **Unique** (specific to one format's architecture).

### 3.1 Visibility / Correlated-Data Record

```
MS v2  :: MAIN table row
  TIME              double  s   (interval midpoint)
  ANTENNA1, ANTENNA2 int         (baseline)
  FEED1, FEED2       int
  DATA_DESC_ID       int         -> (SPECTRAL_WINDOW_ID, POLARIZATION_ID)
  FIELD_ID           int
  PROCESSOR_ID       int
  STATE_ID           int
  SCAN_NUMBER        int
  ARRAY_ID           int
  OBSERVATION_ID     int
  INTERVAL, EXPOSURE double  s
  TIME_CENTROID      double  s
  UVW                double(3) m
  DATA | FLOAT_DATA | LAG_DATA  complex/float(Ncorr,Nfreq)
  SIGMA, WEIGHT               float(Ncorr)
  SIGMA_SPECTRUM, WEIGHT_SPECTRUM float(Ncorr,Nfreq)   [optional]
  FLAG, FLAG_CATEGORY, FLAG_ROW  bool

MS v4  :: correlated_xds (VisibilityXds / SpectrumXds)
  time                 coord [time]              (= MS2 TIME)
  baseline_id          coord [baseline_id]        (replaces ANTENNA1/2 pair via
                                                    baseline_antenna1_name/baseline_antenna2_name)
  frequency            coord [frequency]
  polarization         coord [polarization]       (string labels, e.g. 'XX')
  field_name           coord [time]
  scan_name            coord [time]
  VISIBILITY | SPECTRUM  data [time,baseline,freq,pol]  complex/float
  FLAG                   data [time,baseline,freq,pol]  bool/bit-field
  WEIGHT                 data [time,baseline,freq,pol]  float  (= MS2 WEIGHT_SPECTRUM; SIGMA removed)
  UVW                    data [time,baseline,uvw_label]
  EFFECTIVE_INTEGRATION_TIME  [opt]  (= MS2 EXPOSURE)
  TIME_CENTROID, TIME_CENTROID_EXTRA_PRECISION  [opt]
  EFFECTIVE_CHANNEL_WIDTH, FREQUENCY_CENTROID   [opt]
  attrs: observation_info, processor_info, data_groups, schema_version, creator, type

ASDM/SDM :: Main table row  (+ binary attachment)
  time, interval        (midpoint, duration)
  execBlockId            -> ExecBlock (≈ OBSERVATION)
  scanNumber, subscanNumber
  configDescriptionId    -> ConfigDescription (bundles SpectralWindow+Polarization+... ≈ DATA_DESC_ID)
  fieldId                -> Field
  stateId                -> State
  processorId            -> Processor
  antennaId (per antenna, via Integration/SubScan structure -- row-per-antenna-per-time,
             not row-per-baseline: cross-correlation formed post-hoc by the filler)
  dataOid                -> pointer to external Binary Data Format (BDF) blob
                             holding the actual complex visibility samples
  flagRow (implicit via Flag table cross-reference)

UVFITS :: random-group parameters + data array
  UU, VV, WW      1E/1D  s     (baseline coords, light-seconds)
  DATE (+TIME)    1D     days  (Julian date; split for precision)
  BASELINE        1J           (= 256*ANTENNA1 + ANTENNA2)
  SOURCE ID       1J/1I        -> SOURCE table row (AIPS SU)
  FREQID          1J/1I        -> AIPS FQ row
  INTTIM          1D/1E  s     (= MS2 INTERVAL/EXPOSURE)
  data matrix     [COMPLEX(2-3), STOKES, FREQ, (BAND), RA, DEC]  float32
                    (3rd COMPLEX plane = per-vis weight, else WEIGHT random param used)

FITS-IDI :: UV_DATA table row
  UU/VV/WW(---SIN|---NCP)  1D/1E s
  DATE, TIME               1D days
  BASELINE                 1J     (256*ant1+ant2, same convention as UVFITS)
  ARRAY                    1J     (which ARRAY_GEOMETRY/sub-array)
  SOURCE_ID                1J/1I
  FREQID                   1J/1I
  INTTIM                   1D/1E s
  GATEID, FILTER           1J     (VLBA-specific)
  FLUX (data matrix)       E(COMPLEX,STOKES,FREQ,BAND)  weight is 3rd COMPLEX plane
  WEIGHT (random param)    E(nstokes,nband)   [alternative to per-channel weight]
```

**Field alignment — Visibility/Main record**

| Concept | MS v2 | MS v4 | ASDM/SDM | UVFITS | FITS-IDI | Status |
|---|---|---|---|---|---|---|
| Timestamp (midpoint) | `TIME` | `time` coord | `time` | `DATE`+`TIME` | `DATE`+`TIME` | **Common** |
| Integration/exposure length | `INTERVAL`/`EXPOSURE` | `EFFECTIVE_INTEGRATION_TIME` | `interval` | `INTTIM` | `INTTIM` | **Common** |
| Baseline (ant pair) | `ANTENNA1`/`ANTENNA2` | `baseline_id`+antenna-name coords | reconstructed by filler from per-antenna rows | `BASELINE` (packed) | `BASELINE`+`ARRAY` (packed) | **Common** (representation differs: explicit pair vs. packed integer vs. row-based) |
| uvw coordinates | `UVW` (m) | `UVW` (m, `uvw_label` dim) | (derived, stored in delay model/CalData) | `UU/VV/WW` (light-sec) | `UU/VV/WW` (light-sec) | **Common**, unit differs (m vs. light-s) |
| Complex visibility | `DATA`/`FLOAT_DATA` | `VISIBILITY`/`SPECTRUM` | binary BDF attachment | data-matrix REAL/IMAG plane | `FLUX` column | **Common** |
| Per-vis weight | `WEIGHT`/`SIGMA`(+SPECTRUM) | `WEIGHT` only (`WEIGHT_SPECTRUM` renamed to `WEIGHT`; `SIGMA` deprecated as redundant) | correlator-specific | 3rd COMPLEX plane or `WEIGHT` random param | 3rd COMPLEX plane or `WEIGHT` random param | **Common**, but MS4 drops SIGMA |
| Flags | `FLAG`,`FLAG_ROW`,`FLAG_CATEGORY` | `FLAG` (bool or integer bit-field via `flag_bits`) | `Flag` table (a priori) + correlator flags in BDF | none in-line (external AIPS `FG` table) | `FLAG` table (a priori, table-based) | **Common** concept, in-line vs. external table |
| Spectral-window/pol label | `DATA_DESC_ID` → SPW+POL | `frequency`+`polarization` coords directly (DDI concept deprecated) | `configDescriptionId` | STOKES/FREQ/BAND regular axes | `FREQID` random param + regular axes | **Common**, MS4/ASDM use direct labels/config bundles vs. MS2/FITS integer indirection |
| Field/pointing | `FIELD_ID` | `field_name` coord | `fieldId` | `SOURCE ID`(RA/DEC baked into header if 1 src) | `SOURCE_ID` | **Common** |
| Scan number | `SCAN_NUMBER` | `scan_name` | `scanNumber`/`subscanNumber` | not represented | not represented | **Partial** (MS-family + ASDM only) |
| Sub-array / array id | `ARRAY_ID` | (flattened out; one MS4 = one config) | (subarray via ConfigDescription/antennaId sets) | `ARRAY` implicit (rarely used) | `ARRAY` explicit column | **Partial** |
| Observing state/intent | `STATE_ID` | absorbed in scan-intent keywords | `stateId` | not represented | not represented | **Partial** |
| Processor/backend id | `PROCESSOR_ID` | `processor_info` (global, not per-row) | `processorId` | `CORRELAT` (global header) | `CORRELAT` (global header) | **Partial** — per-row in MS2/ASDM, global in the rest |
| Video point / lag data | `VIDEO_POINT`, `LAG_DATA` | not represented (out of scope) | (correlator BDF specific) | not represented | not represented | **Unique to MS v2** |
| Triple-product (ANTENNA3) | `ANTENNA3`,`FEED3`,`UVW2` | not represented | not represented | not represented | not represented | **Unique to MS v2** |
| Baseline reference antenna | `BASELINE_REF` | removed ("no longer used in VLBI") | (correlator-model tables) | not represented | not represented | **Unique to MS v2** |
| Pulsar bin/gate | `PULSAR_BIN`,`PULSAR_GATE_ID` | not represented | (VLBA-reserved extension tables) | not represented | `GATEID` (VLBA-reserved) | **Partial** (MS2 + FITS-IDI VLBA extension) |
| Data groups / versioning | via separate MS copies or CASA scratch columns | `data_groups` dict (native multi-version VISIBILITY/WEIGHT/FLAG/UVW) | not represented | not represented | not represented | **Unique to MS v4** |
| Bit-field flag reasons | categorical only (`FLAG_CATEGORY` string labels) | native integer bit-field (`flag_bits`) | reason codes in `Flag` table | n/a | `REASON`,`SEVERITY` strings in FLAG table | **Partial**, mechanism differs |

### 3.2 Antenna Record

```
MS v2 :: ANTENNA (row = antenna, static)
  NAME, STATION, TYPE, MOUNT          string
  POSITION            double(3) m   (ITRF/WGS84 X,Y,Z)
  OFFSET              double(3) m   (mount->feed-ref offset)
  DISH_DIAMETER       double m
  ORBIT_ID, MEAN_ORBIT[6]            [opt, space-based]
  PHASED_ARRAY_ID                    [opt]
  FLAG_ROW            bool

MS v4 :: antenna_xds (dataset indexed by antenna_name)
  antenna_name, station_name, mount, telescope_name   coords
  receptor_label, polarization_type                    coords (folds in MS2 FEED table)
  ANTENNA_POSITION      data [antenna_name, cartesian|ellipsoid]
  ANTENNA_DISH_DIAMETER, ANTENNA_EFFECTIVE_DISH_DIAMETER, ANTENNA_BLOCKAGE  [opt]
  ANTENNA_RECEPTOR_ANGLE, ANTENNA_FOCUS_LENGTH                              [opt]
  attrs: overall_telescope_name, relocatable_antennas
  (MS2's OFFSET column dropped -- "no use case found";
   MS2's FEED POL_RESPONSE/BEAM_OFFSET/POSITION dropped, pending a beam-model dataset)

ASDM/SDM :: Antenna + Station (two normalized tables)
  Antenna: antennaId, name, antennaMake, antennaType, dishDiameter,
           position (x,y,z), offset, time, stationId -> Station
  Station: stationId, name, position, type (ANTENNA_PAD | WEATHER_STATION | ...)
  (Station is split out because antennas can be relocated onto different pads --
   ASDM explicitly tracks the antenna<->pad relationship over time; MS2/MS4
   only keep a single STATION name string.)

UVFITS (AIPS AN table) :: analogous to FITS-IDI ARRAY_GEOMETRY, same fields
FITS-IDI :: ARRAY_GEOMETRY (row = antenna within one array)
  ANNAME         8A         (antenna name)
  STABXYZ        3D  m      (station coords rel. to array center)
  DERXYZ         3E  m/s    (velocity, for moving/orbiting antennas)
  ORBPARM        D(norb)    (Keplerian elements, optional)
  NOSTA          1I         (antenna number -- used everywhere else as the antenna key)
  MNTSTA         1J         (mount-type code: 0 alt-az,1 equatorial,2 orbiting,
                              3 X-Y,4/5 Nasmyth,6 aperture-array)
  STAXOF         3E  m      (axis offset)
  DIAMETER       1E  m      [optional]
  header: ARRNAM, FRAME, ARRAYX/Y/Z, TIMESYS, RDATE, GSTIA0, DEGPDY,
          UT1UTC, IATUTC, POLARX, POLARY   (site/Earth-orientation parameters,
          analogous to MS2's per-file MEASURE_REFERENCE keyword, but explicit and numeric)
```

**Field alignment — Antenna record**

| Concept | MS v2 | MS v4 | ASDM/SDM | UVFITS/FITS-IDI | Status |
|---|---|---|---|---|---|
| Antenna name | `NAME` | `antenna_name` | `Antenna.name` | `ANNAME` | **Common** |
| Station/pad name | `STATION` | `station_name` | `Station.name` (separate table, time-tagged) | (folded into `ANNAME`/array) | **Common**, ASDM most explicit |
| Position (geocentric XYZ) | `POSITION` | `ANTENNA_POSITION` | `Antenna.position` | `STABXYZ` (relative to array center) | **Common**, reference point differs (absolute vs. array-relative) |
| Mount type | `MOUNT` (string) | `mount` (string, extended enum incl. Nasmyth/BWG) | `Antenna.antennaType`/mount info in Station | `MNTSTA` (integer code) | **Common**, string vs. numeric code |
| Dish diameter | `DISH_DIAMETER` | `ANTENNA_DISH_DIAMETER` (+ new `EFFECTIVE_DISH_DIAMETER`, `BLOCKAGE`) | `Antenna.dishDiameter` | `DIAMETER` [opt] | **Common** |
| Feed offset from mount | `OFFSET` | *dropped* ("no use case found") | (in Feed table) | `STAXOF` | **Partial** — MS4 removes it |
| Orbit/Keplerian elements | `MEAN_ORBIT`, `ORBIT_ID` | not represented (future work) | (mission-specific) | `ORBPARM` (6-element) | **Partial** |
| Row validity flag | `FLAG_ROW` | n/a (labeled coordinates make row deletion trivial — no renumbering needed) | (Flag table cross-ref) | n/a | **Unique mechanism to MS v2** |
| Phased-array id | `PHASED_ARRAY_ID` | `phased_array_xds` (separate dedicated dataset) | (AlmaCorrelatorMode/Beam) | not represented | **Partial**, MS4 promotes it to a first-class dataset |
| Receptor/polarization type | (in FEED table) | `polarization_type` (folded into antenna_xds) | `Feed.polarizationTypes` | `POLTYA`/`POLTYB` (in ANTENNA table) | **Common**, but MS4 merges Feed into Antenna ("one feed type per antenna") |
| Time-dependence of station assignment | not tracked (antenna position fixed per MS) | not explicitly tracked | `Antenna` has a `time` field for relocations | not tracked | **Unique to ASDM/SDM** |
| Earth-orientation parameters | `MEASURE_REFERENCE` keyword only | `earth_orientation_xds` (future work) | (embedded in delay-model calc) | `GSTIA0/DEGPDY/UT1UTC/IATUTC/POLARX/POLARY` header keywords | **Partial** — FITS-IDI is most explicit; MS4 schema anticipates it |

### 3.3 Spectral Window / Frequency Setup Record

```
MS v2 :: SPECTRAL_WINDOW (row = one spectral window)
  NUM_CHAN            int
  NAME                string
  REF_FREQUENCY       double Hz
  CHAN_FREQ           double(NUM_CHAN) Hz
  CHAN_WIDTH          double(NUM_CHAN) Hz
  EFFECTIVE_BW, RESOLUTION   double(NUM_CHAN) Hz
  TOTAL_BANDWIDTH     double Hz
  NET_SIDEBAND        int
  BBC_NO, BBC_SIDEBAND, IF_CONV_CHAIN, RECEIVER_ID   [opt]
  FREQ_GROUP, FREQ_GROUP_NAME
  DOPPLER_ID          [opt] -> DOPPLER table
  ASSOC_SPW_ID/NATURE [opt]
  MEAS_FREQ_REF, FLAG_ROW
  (paired via DATA_DESCRIPTION.SPECTRAL_WINDOW_ID + POLARIZATION_ID)

MS v4 :: 'frequency' coordinate array on correlated_xds (+ attrs)
  frequency            [frequency]  Hz    (= CHAN_FREQ, but now the array's own coordinate,
                                            not a separate keyed subtable)
  EFFECTIVE_CHANNEL_WIDTH, FREQUENCY_CENTROID   [opt] (as in MAIN record above)
  channel_width, reference_frequency stored as attrs on the frequency coordinate
  spectral_window_name (attr, replaces SPECTRAL_WINDOW_ID + DATA_DESC_ID indirection)
  (DOPPLER/FREQ_OFFSET concepts merged into field_and_source/frequency attrs)

ASDM/SDM :: SpectralWindow (+ Doppler, + DataDescription linking to Polarization)
  spectralWindowId, basebandName, netSideband, numChan,
  refFreq, chanFreqStart/Step OR chanFreqArray, chanWidth(Array),
  resolution, totBandwidth, sidebandProcessingMode,
  assocSpectralWindowId, assocNature, dopplerId, name
  (this table is essentially isomorphic to MS2 SPECTRAL_WINDOW -- MS2 explicitly
   modeled itself on the ASDM/AIPS++ design lineage)

UVFITS (regular data-matrix axes, not a table)
  FREQ axis: CRVALm=REF_FREQ (from AIPS FQ if >1 setup), CDELTm=CH_WIDTH, CRPIXm
  BAND axis: enumerates simultaneous IFs (bands); may be omitted if 1 band/1 setup
  AIPS FQ table (equivalent to FITS-IDI FREQUENCY, when >1 setup exists)

FITS-IDI :: FREQUENCY table (row = one frequency setup, covering all bands)
  FREQID               1J
  BANDFREQ             D(nband)  Hz   (per-band offset from REF_FREQ)
  CH_WIDTH             E(nband)  Hz
  TOTAL_BANDWIDTH       E(nband)  Hz
  SIDEBAND             J(nband)       (+1 upper / -1 lower)
  (channel freq computed algebraically from header CRVAL/CRPIX/CDELT + these
   offsets -- channel centers are NOT tabulated explicitly, unlike MS2's
   per-channel CHAN_FREQ array)
```

**Field alignment — Spectral setup record**

| Concept | MS v2 | MS v4 | ASDM/SDM | UVFITS/FITS-IDI | Status |
|---|---|---|---|---|---|
| Number of channels | `NUM_CHAN` | `len(frequency)` (implicit in array shape) | `numChan` | `NO_CHAN` (global header keyword) | **Common**, MS4 makes it implicit |
| Per-channel center frequency | `CHAN_FREQ` (explicit array) | `frequency` coordinate (explicit array) | `chanFreqArray`/`chanFreqStart+Step` | computed via `CRVAL`/`CDELT`/`CRPIX` (not tabulated per-channel) | **Common** concept; UVFITS/FITS-IDI are the only ones requiring algebraic reconstruction |
| Channel width | `CHAN_WIDTH` | `frequency` coord attr / `EFFECTIVE_CHANNEL_WIDTH` | `chanWidth` | `CH_WIDTH` (FITS-IDI) / `CDELT` (UVFITS) | **Common** |
| Reference frequency | `REF_FREQUENCY` | attribute on `frequency` coord | `refFreq` | `REF_FREQ` global header | **Common** |
| Total bandwidth | `TOTAL_BANDWIDTH` | derivable | `totBandwidth` | `TOTAL_BANDWIDTH` | **Common** |
| Sideband | `NET_SIDEBAND` | (attr) | `netSideband` | `SIDEBAND` | **Common** |
| Multi-band ("IF") structure | via multiple SPW rows + `FREQ_GROUP` | multiple `frequency` coordinates/partitions | via multiple SpectralWindow rows tied through `ConfigDescription` | dedicated **BAND** regular axis (native concept) | **Partial** — only UVFITS/FITS-IDI treat "band" as a first-class orthogonal axis |
| Effective bandwidth/resolution (post-averaging) | `EFFECTIVE_BW`, `RESOLUTION` | `EFFECTIVE_CHANNEL_WIDTH` | (in SpectralWindow, e.g. `effectiveBw`) | not represented | **Partial** |
| Doppler tracking reference | `DOPPLER_ID` -> `DOPPLER` table | folded into `field_and_source_xds` attrs (`doppler_shift_velocity`) | `dopplerId` -> `Doppler` table | `VELTYP`/`VELDEF`/`RESTFREQ`/`SYSVEL` in `SOURCE` table | **Common**, mechanism differs (dedicated table vs. attrs vs. source-table fields) |
| Baseband/IF electronics id | `BBC_NO`, `BBC_SIDEBAND`, `IF_CONV_CHAIN` | not carried (instrument-specific, out of scope) | `basebandName` | not represented | **Unique to MS v2/ASDM** |
| Frequency-offset (per-antenna, time-var.) | `FREQ_OFFSET` table | not represented | `FreqOffset` table | not represented | **Unique to MS v2/ASDM** |
| Associated/derived SPWs (e.g. channel-zero) | `ASSOC_SPW_ID`/`ASSOC_NATURE` | not represented | `assocSpectralWindowId`/`assocNature` | not represented | **Unique to MS v2/ASDM** |

### 3.4 Field / Source / Ephemeris Record

```
MS v2 :: FIELD (static position) + SOURCE (time-variable properties, optional)
  FIELD:   NAME, CODE, TIME, NUM_POLY,
           DELAY_DIR/PHASE_DIR/REFERENCE_DIR  double(2,NUM_POLY+1) rad
           SOURCE_ID [opt->SOURCE], EPHEMERIS_ID [opt], FLAG_ROW
  SOURCE:  SOURCE_ID, TIME, INTERVAL, SPECTRAL_WINDOW_ID,
           NAME, CALIBRATION_GROUP, CODE,
           DIRECTION, POSITION [opt], PROPER_MOTION,
           NUM_LINES, TRANSITION[], REST_FREQUENCY[], SYSVEL[],
           SOURCE_MODEL, PULSAR_ID

MS v4 :: field_and_source_xds  (merges MS2 FIELD + SOURCE + EPHEMERIS into ONE dataset)
  source_name, field_name          coords
  FIELD_PHASE_CENTER_DIRECTION     (= MS2 PHASE_DIR)
  FIELD_REFERENCE_CENTER_DIRECTION (= MS2 REFERENCE_DIR)
  SOURCE_DIRECTION                 (JPL-Horizons style)
  LINE_REST_FREQUENCY, LINE_SYSTEMIC_VELOCITY  (= MS2 REST_FREQUENCY/SYSVEL)
  OBSERVER_POSITION
  -- ephemeris variant (FieldSourceEphemerisXds) additionally carries:
  SOURCE_LOCATION, SOURCE_RADIAL_VELOCITY, NORTH_POLE_POSITION_ANGLE,
  SUB_OBSERVER_DIRECTION, SUB_SOLAR_POSITION, HELIOCENTRIC_RADIAL_VELOCITY,
  OBSERVER_PHASE_ANGLE   (JPL Horizons-derived quantities; MS2's separate,
                           loosely-specified EPHEMERIS table format is replaced)
  MS2's FIELD_DELAY_CENTER dropped ("no use case found");
  MS2's per-FIELD EPHEMERIS_ID dropped (one ephemeris dataset per MS v4 only)

ASDM/SDM :: Field + Source + Ephemeris (three normalized tables)
  Field:  fieldId, fieldName, code, time, delayDir, phaseDir, referenceDir,
          numPoly, sourceId [-> Source]
  Source: sourceId, time, interval, spectralWindowId, sourceName, code,
          direction, properMotion, numLines, transition[], restFrequency[],
          sysVel[], position [opt]
  Ephemeris: ephemerisId, time series of (dir, distance, radVel), observerLocation
  (near-isomorphic to MS2's own Field/Source/Ephemeris split -- again reflecting
   the direct lineage)

UVFITS/FITS-IDI :: SOURCE table (or header keywords if single source)
  SOURCE_ID, SOURCE (name), QUAL, CALCODE, FREQID
  IFLUX/QFLUX/UFLUX/VFLUX, ALPHA, FREQOFF     (per-band flux + spectral index --
                                                 UNIQUE to FITS-IDI/UVFITS; no
                                                 equivalent in any MS variant)
  RAEPO/DECEPO/EQUINOX, RAAPP/DECAPP
  PMRA, PMDEC, PARALLAX, EPOCH
  SYSVEL[], VELTYP, VELDEF, RESTFREQ[]
  (no dedicated ephemeris table; moving-source support is minimal/absent)
```

**Field alignment — Field/Source record**

| Concept | MS v2 | MS v4 | ASDM/SDM | UVFITS/FITS-IDI | Status |
|---|---|---|---|---|---|
| Field/source name | `FIELD.NAME` | `field_name`/`source_name` | `Field.fieldName`/`Source.sourceName` | `SOURCE` | **Common** |
| Phase-center direction | `PHASE_DIR` | `FIELD_PHASE_CENTER_DIRECTION` | `Field.phaseDir` | `RAEPO`/`DECEPO` (+`RAAPP`/`DECAPP`) | **Common** |
| Reference/position-switch direction | `REFERENCE_DIR` | `FIELD_REFERENCE_CENTER_DIRECTION` | `Field.referenceDir` | not represented | **Partial** — single-dish-oriented, MS-family only |
| Delay-tracking center | `DELAY_DIR` | *dropped* ("no use case found") | `Field.delayDir` | not represented | **Partial**, deprecated in MS4 |
| Polynomial time-dependence of direction | `NUM_POLY` + coefficient array | not modeled the same way (ephemeris dataset uses explicit time series instead) | `Field.numPoly` | not represented | **Partial** — MS2/ASDM only |
| Proper motion / parallax | `SOURCE.PROPER_MOTION` | not explicit (could derive from ephemeris) | `Source.properMotion` | `PMRA`,`PMDEC`,`PARALLAX` | **Common** |
| Spectral line rest frequency / sysvel | `REST_FREQUENCY`/`SYSVEL` (SOURCE) | `LINE_REST_FREQUENCY`/`LINE_SYSTEMIC_VELOCITY` | `Source.restFrequency`/`sysVel` | `RESTFREQ`/`SYSVEL` | **Common** |
| Ephemeris / moving-source geometry | separate `EPHEMERIS` table (CASA-specific, ad hoc format) | `FieldSourceEphemerisXds` — explicitly modeled on JPL Horizons output (sub-observer point, N-pole angle, phase angle, etc.) | `Ephemeris` table | not represented | **Unique to MS-family/ASDM**, MS4 by far the most complete |
| Flux density / spectral index per source | not represented (belongs to CASA component lists / calibrator catalogs instead) | not represented | not represented | `IFLUX/QFLUX/UFLUX/VFLUX`, `ALPHA` | **Unique to UVFITS/FITS-IDI** |
| Calibrator code/qualifier | `SOURCE.CODE` | (attr) | `Field.code` | `CALCODE`, `QUAL` | **Common** |
| Multiple transitions per source/spw | `NUM_LINES`,`TRANSITION[]` | `line_label`/`line_names` (coordinate array) | `Source.transition[]` | (one `RESTFREQ` per band only — no named transition list) | **Partial** |

### 3.5 Weather Record

```
MS v2 :: WEATHER (key: ANTENNA_ID, TIME)
  H2O, IONOS_ELECTRON, PRESSURE, REL_HUMIDITY, TEMPERATURE,
  DEW_POINT, WIND_DIRECTION, WIND_SPEED    [all optional]
  + matching *_FLAG boolean columns for each

MS v4 :: weather_xds (key: station_name, time/time_weather)
  STATION_POSITION   (NEW -- MS2 has no station-position concept in WEATHER,
                       it just uses ANTENNA_ID; MS4 explicitly separates
                       weather-station location from antenna location)
  H2O, IONOS_ELECTRON, PRESSURE, REL_HUMIDITY, TEMPERATURE, DEW_POINT,
  WIND_DIRECTION, WIND_SPEED   [same physical quantities, no *_FLAG columns --
                                 flagging handled by NaN or the general flag
                                 mechanism instead of dedicated flag columns]

ASDM/SDM :: Weather (key: stationId, time)
  pressure, relHumidity, temperature, dewPoint, windDirection, windSpeed,
  windMax [ASDM-specific addition]

FITS-IDI :: WEATHER (key: ANTENNA_NO, TIME) -- UVFITS has none
  TEMPERATURE, PRESSURE, DEWPOINT   (Centigrade / millibar, non-SI units --
                                      contrast with MS's Kelvin/Pascal)
  WIND_VELOCITY, WIND_DIRECTION
  WVR_H2O, IONOS_ELECTRON  [optional]
  PRECIPITATION            [optional, UNIQUE to FITS-IDI]
```

**Field alignment — Weather record**

| Concept | MS v2 | MS v4 | ASDM/SDM | FITS-IDI | Status |
|---|---|---|---|---|---|
| Temperature | `TEMPERATURE` (K) | `TEMPERATURE` (K) | `temperature` | `TEMPERATURE` (°C) | **Common**, unit differs |
| Pressure | `PRESSURE` (hPa) | `PRESSURE` (Pa) | `pressure` | `PRESSURE` (mbar) | **Common**, unit differs |
| Humidity | `REL_HUMIDITY` | `REL_HUMIDITY` | `relHumidity` | not represented | **Partial** |
| Dew point | `DEW_POINT` | `DEW_POINT` | `dewPoint` | `DEWPOINT` | **Common** |
| Wind speed/direction | `WIND_SPEED`/`WIND_DIRECTION` | `WIND_SPEED`/`WIND_DIRECTION` | `windSpeed`/`windDirection` | `WIND_VELOCITY`/`WIND_DIRECTION` | **Common** |
| Water-vapor column | `H2O` | `H2O` | (via WVR-specific tables) | `WVR_H2O` | **Common** |
| Ionospheric electron column | `IONOS_ELECTRON` | `IONOS_ELECTRON` | not represented | `IONOS_ELECTRON` | **Common** |
| Precipitation accumulation | not represented | not represented | not represented | `PRECIPITATION` | **Unique to FITS-IDI** |
| Max wind gust | not represented | not represented | `windMax` | not represented | **Unique to ASDM** |
| Per-quantity flag columns | explicit `*_FLAG` booleans | none (NaN-as-flag convention) | (external Flag table) | none | **Unique mechanism to MS v2** |
| Weather-station identity separate from antenna | no (`ANTENNA_ID` key) | yes (`station_name` + `STATION_POSITION`) | yes (`Station` type = WEATHER_STATION) | no (`ANTENNA_NO` key) | **Partial** — MS4/ASDM decouple station from antenna |

### 3.6 System Calibration / Tsys Record

```
MS v2 :: SYSCAL (key: ANTENNA_ID, FEED_ID, SPECTRAL_WINDOW_ID, TIME)
  PHASE_DIFF, TCAL, TRX, TSKY, TSYS, TANT, TANT_TSYS         [scalar, optional]
  TCAL_SPECTRUM ... TANT_TSYS_SPECTRUM                        [per-channel, optional]
  + matching *_FLAG columns

MS v4 :: system_calibration_xds (key: antenna_name, receptor_label, time)
  PHASE_DIFFERENCE, TCAL, TRX, TSKY, TSYS, TANT, TANT_SYS
  (renamed TANT_TSYS -> TANT_SYS; per-channel vs scalar distinguished by which
   optional 'frequency'/'frequency_system_cal' dim is present, rather than by
   separate *_SPECTRUM column names as in MS2)

ASDM/SDM :: CalDevice + CalData + CalReduction (calibration-load switching
             and derived Tsys values, considerably more normalized than MS2/MS4:
             separates the *raw* load/noise-diode switching record (CalDevice)
             from the *derived* calibration product (CalReduction))

FITS-IDI :: SYSTEM_TEMPERATURE (key: ANTENNA_NO, TIME, per polarization 1/2)
  TSYS_1/TSYS_2   E(nband) K
  TANT_1/TANT_2   E(nband) K
  (no TRX, TSKY, TCAL, or phase-difference fields at all --
   substantially less complete than the MS-family SYSCAL table)

UVFITS :: no equivalent table (Tsys handled by AIPS as external correction
           to be applied to the CALIBRATION table gains instead)
```

**Field alignment — System calibration record**

| Concept | MS v2 | MS v4 | ASDM/SDM | FITS-IDI | UVFITS | Status |
|---|---|---|---|---|---|---|
| System temperature | `TSYS`(+SPECTRUM) | `TSYS` | (derived in CalReduction) | `TSYS_1/2` | not represented | **Common** |
| Antenna temperature | `TANT` | `TANT` | (derived) | `TANT_1/2` | not represented | **Common** |
| Receiver temperature | `TRX` | `TRX` | (CalDevice) | not represented | not represented | **Partial** |
| Sky temperature | `TSKY` | `TSKY` | not represented | not represented | not represented | **Partial** |
| Calibration (noise-diode) temperature | `TCAL` | `TCAL` | `CalDevice.calLoadTemp`-type fields | not represented | not represented | **Partial** |
| Tant/Tsys ratio | `TANT_TSYS` | `TANT_SYS` | (derivable) | not represented | not represented | **Partial** |
| Receptor/phase difference | `PHASE_DIFF` | `PHASE_DIFFERENCE` | not represented | not represented | not represented | **Partial** |
| Explicit raw-switching record (load/noise cal states) | not represented (implicit in STATE/SYSCAL) | not represented | `CalDevice` (explicit, first-class) | not represented | not represented | **Unique to ASDM/SDM** |

### 3.7 Observation / Project / Execution-Block Record

```
MS v2 :: OBSERVATION (row = one observation/epoch)
  TELESCOPE_NAME, TIME_RANGE, OBSERVER, LOG, SCHEDULE_TYPE, SCHEDULE,
  PROJECT, RELEASE_DATE, FLAG_ROW

MS v4 :: observation_info (attribute dict on correlated_xds, not a row-based table)
  observer, project, release_date, telescope_name  (same content, restructured
  from a table with FLAG_ROW into a plain metadata dict since an MS v4 already
  corresponds to exactly one observation/config by construction)

ASDM/SDM :: ExecBlock + SBSummary (project/scheduling-block hierarchy)
  ExecBlock:  execBlockId, startTime, endTime, execBlockNum, observerName,
              telescopeName, configName, sbId [-> SBSummary], antennaId[]
              (i.e., explicitly enumerates which antennas participated)
  SBSummary:  sbSummaryId, sbName, projectId, piName, numberScans,
              (project/proposal metadata; no equivalent in MS2/MS4 at all)

UVFITS/FITS-IDI :: header keywords only (no dedicated binary table)
  TELESCOP, OBSERVER, DATE-OBS   (+ HISTORY cards for processing provenance)
```

**Field alignment — Observation record**

| Concept | MS v2 | MS v4 | ASDM/SDM | UVFITS/FITS-IDI | Status |
|---|---|---|---|---|---|
| Telescope name | `TELESCOPE_NAME` | `telescope_name` (attr, + per-antenna `telescope_name` for heterogeneous arrays) | `ExecBlock.telescopeName` | `TELESCOP` header | **Common** |
| Observer | `OBSERVER` | `observer` (attr) | `ExecBlock.observerName` | `OBSERVER` header | **Common** |
| Time range | `TIME_RANGE` | (derivable from `time` coord extrema) | `ExecBlock.startTime/endTime` | `DATE-OBS` (start only) | **Common** |
| Project code | `PROJECT` | `project` (attr) | `SBSummary.projectId` | not represented | **Partial** |
| Data release/proprietary date | `RELEASE_DATE` | `release_date` (attr) | (archive metadata, outside SDM proper) | not represented | **Partial**, MS-family only |
| Raw observing schedule/log | `SCHEDULE`,`LOG` | not carried | (Scheduling Block XML, external to core SDM) | `HISTORY` cards (processing log only, not the *observing* schedule) | **Partial** |
| Proposal/PI metadata | not represented | not represented | `SBSummary.piName`, etc. | not represented | **Unique to ASDM/SDM** |
| Antenna participation list per block | implicit (ANTENNA table + data presence) | implicit | `ExecBlock.antennaId[]` (explicit) | not represented | **Unique to ASDM/SDM** |

### 3.8 Polarization Setup Record

```
MS v2 :: POLARIZATION (row = one polarization product set)
  NUM_CORR, CORR_TYPE[NUM_CORR], CORR_PRODUCT[2,NUM_CORR], FLAG_ROW

MS v4 :: 'polarization' coordinate (string labels directly, e.g. ['XX','XY','YX','YY'])
  optional 'polarization_mixed' data var for baseline- or antenna-dependent
  mixed bases (e.g. mixed circular/linear VLBI stations) -- NEW, not
  representable at all in MS2's single global CORR_TYPE list

ASDM/SDM :: Polarization (row = one polarization setup, referenced via
             ConfigDescription/DataDescription)
  numCorr, corrType[], corrProduct[]     (isomorphic to MS2)

UVFITS/FITS-IDI :: STOKES regular axis (CRVAL/CDELT/CRPIX + numeric codes)
  Stokes codes: 1=I,2=Q,3=U,4=V, -1=RR,-2=LL,-3=RL,-4=LR, -5=XX,-6=YY,-7=XY,-8=YX
  (a single global numeric code list, not a per-baseline settable table)
```

**Field alignment — Polarization record**

| Concept | MS v2 | MS v4 | ASDM/SDM | UVFITS/FITS-IDI | Status |
|---|---|---|---|---|---|
| Number of correlation products | `NUM_CORR` | `len(polarization)` | `numCorr` | `NO_STKD` (header) | **Common** |
| Correlation-product type | `CORR_TYPE` (int, Stokes enum) | `polarization` (string label) | `corrType` | `STK_1`+`CDELT`/Stokes code table | **Common**, MS4 uses human-readable strings vs. numeric codes elsewhere |
| Receptor cross-product mapping | `CORR_PRODUCT` | (implicit in polarization label, e.g. 'XY') | `corrProduct` | (implicit in Stokes code) | **Common** |
| Per-baseline/antenna mixed polarization basis | not representable | `polarization_mixed` (explicit) | not representable | not representable | **Unique to MS v4** |
| Row validity flag | `FLAG_ROW` | n/a | (Flag table) | n/a | **Unique to MS v2** |

### 3.9 Pointing Record

```
MS v2 :: POINTING (key: ANTENNA_ID, TIME)
  NAME, NUM_POLY, TIME_ORIGIN
  DIRECTION, TARGET               double(2,NUM_POLY+1) rad
  POINTING_OFFSET, SOURCE_OFFSET  [opt]
  ENCODER                          [opt]
  POINTING_MODEL_ID                [opt]
  TRACKING, ON_SOURCE, OVER_THE_TOP  bool

MS v4 :: pointing_xds (key: antenna_name, time/time_pointing[, n_polynomial])
  POINTING_BEAM              (= MS2 DIRECTION w/ pointing correction applied;
                                explicitly documented relationship to the ASDM
                                A_target/A_offset/A_encoder chain, resolving an
                                ambiguity that existed in MS2's definition)
  POINTING_DISH_MEASURED     (= MS2 ENCODER)
  POINTING_OVER_THE_TOP      (= MS2 OVER_THE_TOP)
  MS2's TARGET, SOURCE_OFFSET, ON_SOURCE dropped as "redundant... contained in
  field_and_source_xds"; TRACKING dropped ("no use case found")

ASDM/SDM :: Pointing (+ PointingModel)
  antennaId, time, interval, encoder (A_encoder), target (A_target),
  offset (A_offset), pointingModelId, pointingTracking
  (ASDM is the ORIGINAL source of the encoder/target/offset decomposition;
   both MS2 and MS4 derive their pointing semantics from this ASDM definition,
   with MS4's documentation explicitly reproducing the ASDM formulas)

UVFITS/FITS-IDI :: not represented at all
```

**Field alignment — Pointing record**

| Concept | MS v2 | MS v4 | ASDM/SDM | UVFITS/FITS-IDI | Status |
|---|---|---|---|---|---|
| Commanded/actual pointing direction | `DIRECTION` | `POINTING_BEAM` | `pointingDirection` (derived), `target`+`offset` (raw) | not represented | **Common** (MS-family + ASDM only) |
| Encoder reading | `ENCODER` | `POINTING_DISH_MEASURED` | `encoder` | not represented | **Common** |
| Over-the-top flag | `OVER_THE_TOP` | `POINTING_OVER_THE_TOP` | (derivable) | not represented | **Common** |
| Target field direction | `TARGET` | *dropped* (redundant with field_and_source_xds) | `target` | not represented | **Partial** |
| On-source flag | `ON_SOURCE` | *dropped* (redundant) | (derivable) | not represented | **Partial** |
| Tracking flag | `TRACKING` | *dropped* ("no use case found") | `pointingTracking` | not represented | **Partial** |
| Polynomial time expansion | `NUM_POLY`+coeffs | `n_polynomial` dim (optional) | (via Interval-based rows) | not represented | **Common** |

---

## 4. Architectural Differences Not Captured by Field Tables

1. **Row vs. array vs. XML granularity.** MS2 and FITS-IDI/UVFITS store one physical *record* per baseline-timestamp (or per antenna-timestamp for ancillary tables); MS4 instead stores whole **n-dimensional blocks** (time × baseline × frequency × polarization) as single array variables, eliminating the row concept entirely. ASDM is unique in storing the bulk visibility samples **outside** the XML metadata tables entirely, in separate Binary Data Format (BDF) blobs referenced only by an opaque `dataOid`/`Tag`.

2. **Identifier philosophy.** MS2/ASDM/UVFITS/FITS-IDI all use small integer or generated-tag IDs requiring a subtable lookup to get anything human-readable. MS4 deliberately replaces almost all such IDs with descriptive string labels (`antenna_name`, `field_name`, `spectral_window_name`) specifically so that data can be sub-selected or combined without renumbering — this is called out explicitly in the XRADIO "Summary of Key Changes."

3. **Self-description.** An MS v4 dataset is required to be fully self-describing (metadata + data always travel together as one xarray `DataTree`). MS2 is not always self-describing in practice (calibration/sort tables can reference sibling MSes). ASDM is maximally normalized/relational — nearly every table exists to avoid duplicating information found elsewhere. UVFITS/FITS-IDI sit in between: a UVFITS file *can* be self-contained (single source, single frequency setup) or require companion AN/FQ/SU tables.

4. **Versioning of derived data products.** Only MS4 has a native, schema-level concept of parallel "data groups" (e.g., raw vs. calibrated vs. imaging-weighted visibilities coexisting with shared flag/uvw arrays). MS2 handles this via ad hoc CASA "scratch columns" (`CORRECTED_DATA`, `MODEL_DATA`) that are not part of the formal MS2 definition. ASDM and UVFITS/FITS-IDI have no equivalent — a new file/table must be written for each processing stage.

5. **Weight semantics.** MS2 carries both `WEIGHT` (per-correlator) and `SIGMA` (per-correlator rms) as quasi-redundant columns, plus optional `*_SPECTRUM` variants. MS4 collapses this to a single per-channel `WEIGHT` array (defined as 1/σ²), explicitly removing `SIGMA` as redundant. UVFITS/FITS-IDI support three distinct, mutually exclusive weighting conventions (fractional-integration-time, validity flag, or inverse-variance) selected by the `WEIGHTYP` keyword — a flexibility not present in either MS version.

6. **Flagging granularity.** MS2's `FLAG_CATEGORY` stores parallel flag layers per named category, reconciled into a single cumulative `FLAG`. MS4 instead supports a genuine integer bit-field per flag sample (`flag_bits` attribute mapping bit positions to reasons), which is more compact than MS2's category stack. ASDM and FITS-IDI both externalize a priori flagging into a separate `Flag`/`FLAG` table of time/antenna/frequency ranges rather than per-sample columns; UVFITS has no native in-file flagging table at all (AIPS uses an external `FG` table appended after import).

7. **Coordinate/reference-frame handling.** MS2 uses the AIPS++ "Measures" system (column-based reference frame + row-based override only for Doppler-tracked SPWs). MS4 adopts a similar convention but ties measures directly to the `xarray` attribute system and standardizes on astropy/JPL-Horizons conventions for ephemerides. FITS-IDI/UVFITS encode frames as header keywords (`EQUINOX`, `FRAME`, `TIMESYS`) applying globally to an entire table, which is less flexible when mixing reference frames within one file.

---

## 5. Summary: Format Selection Guidance

| If you need to... | Best-suited format |
|---|---|
| Interoperate with legacy VLBI correlators / AIPS pipelines | **FITS-IDI** (correlator output) / **UVFITS** (AIPS-native product) |
| Run CASA calibration/imaging today | **MS v2** |
| Build cloud-native, parallel (dask/xarray) processing pipelines; combine many observations in a Processing Set | **MS v4** |
| Ingest raw, unprocessed ALMA/VLA observatory data with full provenance/scheduling metadata | **ASDM/SDM** |
| Preserve multiple simultaneous "versions" of the same visibilities (raw/calibrated/imaging weights) in one container | **MS v4** (native `data_groups`); MS v2 only informally (scratch columns) |
| Represent heterogeneous VLBI arrays, phased-array feeds/stations, or full ephemeris geometry natively | **MS v4** |
