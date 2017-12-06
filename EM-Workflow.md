WSDL can be found on **/ispyb/ispyb-ws/ispybWS/ToolsForEMWebService?wsdl**

# Steps

1. [addMovie](#addMovie)
2. [addMotionCorrection](#addMotionCorrection)
3. [addCFT](#addCFT)

***

## addMovie

### Method Signature

```
@WebParam(name = "proposal") String proposal,
                        @WebParam(name = "proteinAcronym") String proteinAcronym,
			@WebParam(name = "sampleAcronym") String sampleAcronym,
			@WebParam(name = "movieDirectory") String movieDirectory,
			@WebParam(name = "movieFullPath") String movieFullPath,
			@WebParam(name = "movieNumber") String movieNumber,
			@WebParam(name = "micrographFullPath") String micrographFullPath,
			@WebParam(name = "micrographSnapshotFullPath") String micrographSnapshotFullPath,
			@WebParam(name = "xmlMetaDataFullPath") String xmlMetaDataFullPath,
			@WebParam(name = "voltage") String voltage,
			@WebParam(name = "sphericalAberration") String sphericalAberration,
			@WebParam(name = "amplitudeContrast") String amplitudeContrast,
			@WebParam(name = "magnification") String magnification,
			@WebParam(name = "scannedPixelSize") String scannedPixelSize,
			@WebParam(name = "imagesCount") String imagesCount,
			@WebParam(name = "dosePerImage") String dosePerImage,
			@WebParam(name = "positionX") String positionX,
			@WebParam(name = "positionY") String positionY,
			@WebParam(name = "beamlineName") String beamlineName,
			@WebParam(name = "gridSquareSnapshotFullPath") String gridSquareSnapshotFullPath,
                        @WebParam(name = "startTime") String stringStartTime
```

Fields:
* **proposal**: Proposal type and proposal number of the current experiment. For instance: mx415
* **sampleAcronym**: Acronym of the sample. 
* **movieDirectory**: [DATACOLLECTION.imageDirectory] Directory that contains movies and will identify the grid square as a data collection. 
* **movieFullPath**: [MOVIE.movieFullPath] The full path of the movie. 
* **movieNumber**: [MOVIE.movieNumber] The unique number of a movie for a grid square. 
* **micrographFullPath**: [MOVIE.micrographFullPath] Full path of a micrograph produced by instrument.
* **micrographSnapshotFullPath**: [MOVIE.micrographSnapshotFullPath] Full path of a snapshot of the micrograph.
* **xmlMetaDataFullPath**: [MOVIE.xmlMetaDataFullPath] Full path of a XML file containing movie metadata.
* **voltage**: [DATACOLLECTION.voltage] Microscope voltage in kV.
* **sphericalAberration**: [DATACOLLECTION.sphericalAberration]Spherical aberration in mm.
* **amplitudeContrast**: [DATACOLLECTION.amplitudeContrast]Amplitude contrast.
* **magnification**: [DATACOLLECTION.magnification]Magnification.
* **pixelSizeOnImage**: [DATACOLLECTION.pixelSizeOnImage]scanned pixel size in microns.
* **numberOfImages**: [DATACOLLECTION.numberOfImages] Number of frames in a movie.
* **dosePerImage**: [MOVIE.dosePerImage] Dose per image in e/Å².
* **positionX**: [MOVIE.positionX] X position of movie.
* **positionY**: [MOVIE.positionY] Y position of movie.
* **beamlineName**
* **startTime** SimpleDateFormat dt = new SimpleDateFormat("yyyyy-mm-dd hh:mm:ss");

## addMotionCorrection

### Method Signature

```
public void addMotionCorrection(
			@WebParam(name = "proposal") String proposal,
			@WebParam(name = "movieFullPath") String movieFullPath,
			@WebParam(name = "firstFrame") String firstFrame,
			@WebParam(name = "lastFrame") String lastFrame,
			@WebParam(name = "dosePerFrame") String dosePerFrame,
			@WebParam(name = "doseWeight") String doseWeight,
			@WebParam(name = "totalMotion") String totalMotion,
			@WebParam(name = "averageMotionPerFrame") String averageMotionPerFrame,
			@WebParam(name = "driftPlotFullPath") String driftPlotFullPath,
			@WebParam(name = "micrographFullPath") String micrographFullPath,
			@WebParam(name = "micrographSnapshotFullPath") String micrographSnapshotFullPath,
			@WebParam(name = "correctedDoseMicrographFullPath") String correctedDoseMicrographFullPath,
			@WebParam(name = "logFileFullPath") String logFileFullPath			)
```

Fields:
* **proposal**: Proposal type and proposal number of the current experiment. For instance: mx415
* **movieDirectory**: Directory that contains movies and will identify the grid square as a data collection.
* **micrographFullPath**: Full path of a MRC file containing the micrograph.
* **correctedDoseMicrographFullPath**: Full path of a MRC file containing the micrograph corrected for dose.
* **micrographSnapshotFullPath**: Full path of a PNG file containing snapshot of micrograph.
* **driftPlotFullPath**: Full path of a PNG file containing plots of global shifts.
* **logFileFullPath**: Full path to the log file of motion correction.

## addCTF

### Method Signature

```
public void addCTF(
			@WebParam(name = "proposal") String proposal,
			@WebParam(name = "movieFullPath") String movieFullPath,
			@WebParam(name = "spectraImageSnapshotFullPath") String spectraImageSnapshotFullPath,
			@WebParam(name = "spectraImageFullPath") String spectraImageFullPath,
			@WebParam(name = "defocusU") Float defocusU,
			@WebParam(name = "defocusV") Float defocusV,
			@WebParam(name = "angle") Float angle,
			@WebParam(name = "crossCorrelationCoefficient") Float crossCorrelationCoefficient,
			@WebParam(name = "resolutionLimit") String resolutionLimit,
			@WebParam(name = "estimatedBfactor") String estimatedBfactor,
			@WebParam(name = "logFilePath") String logFilePath
			)
```

Fields:
* **proposal**: Proposal type and proposal number of the current experiment. For instance: mx415
* **movieFullPath**: [MOVIE.movieFullPath] The full path of the movie. 
* **spectraImageSnapshotFullPath**: Full path of a JPEG snapshot of the spectra image.
* **spectraImageFullPath**: Full path to the MRC file of the spectra image.
* **defocusU**: Defocus U in Å.
* **defocusV**: Defocus V in Å.
* **angle**: angle in degrees.
* **crossCorrelationCoefficient**: The Cross Correlation Coefficient (CCC).
* **resolutionLimit**: Resolution limit in Å.
* **estimatedBfactor**: Estimated B factor in Å².
* **logFilePath**: full path to the log file of CTF estimation