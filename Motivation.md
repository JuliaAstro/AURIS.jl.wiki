# Performance

## Issues

1. The CASA has poor performance, particularly when calibrating VLA data. Greater than 12 hours to process a few hours of data is not uncommon.
2. The FFT (imaging) method introduces a critical path in the data processing.
3. The FFT method does not leverage the massive parallelism inherent in interferometry data.
4.The FFT method unnecessarily creates images when generating light curves of point sources.

## Solutions

1. The software should leverage the massive parallelism of interferometry data by using parallel and distributed computing resources.
2. The software should process data in UV or visibility space instead of using the FFT method.
3. The software should optimize the use of memory resources.

# Accuracy

## Issues

1. The FFT method reduces the sensitivity of the calibrated data by ≈20%, because it interpolates nonuniformly sampled data onto a uniform grid and smears the noise across the image. Therefore, it generates correlated data that is not adequately addressed during the data processing.
2. The FFT method inherently uses a tangent plane projection that is not ideal for wide-field imaging and distorts the off-axis image.
3. The FFT-CLEAN method does not accurately measure the polarization of the data.
4. The CLEAN algorithm is a suboptimal optimization algorithm and is non-deterministic.

## Solutions

1. The software should process the data in UV space instead of using the FFT method to preserve the sensitivity of the data.
2. The software should use closure relations when appropriate to improve calibration of the data.
3. The software should simultaneously calculate all Stokes parameters.
4. The software should use the appropriate geographical projections when necessary, instead of only using the tangent plane projection.
5. The software should use optimal methods for analyzing sparse data.

# Complexity

## Issues

1. The FFT method is based on a suboptimal design that results in unnecessary complexity to correct for the inherent weaknesses of the method.

## Solutions

1. The software should be based on an optimal design that results in reduced complexity.
