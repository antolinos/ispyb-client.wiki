WSDL can be found on **/ispyb/ispyb-ws/ispybWS/ToolsForEMWebService?wsdl**

# Steps

1. [addMovie](#addMovie)
2. [addMotionCorrection](#addMotionCorrection)
3. [addCFT](#addCFT)

***

## addMovie

### Method Signature

```
public void addMovie(
			@WebParam(name = "proposal") String proposal,
			@WebParam(name = "sampleAcronym") String sampleAcronym,
			@WebParam(name = "movieDirectory") String movieDirectory,
			@WebParam(name = "movieFileName") String movieFileName,
			@WebParam(name = "micrographPath") String micrographPath,
			@WebParam(name = "thumbnailMicrographPath") String thumbnailMicrographPath,
			@WebParam(name = "xmlMetaDataPath") String xmlMetaDataPath
			@WebParam(name = "voltage") Float voltage
			@WebParam(name = "sphericalAberration") Float sphericalAberration
			@WebParam(name = "amplitudeContrast") Float amplitudeContrast
			@WebParam(name = "magnification") Float magnification
			@WebParam(name = "scannedPixelSize") Float scannedPixelSize
			@WebParam(name = "noImages") Integer noImages
			@WebParam(name = "dosePerImage") Float dosePerImage
			)
```

Fields:
* **proposal**: Proposal type and proposal number of the current experiment. For instance: mx415
* **sampleAcronym**: Acronym of the sample. 
* **movieDirectory**: [DATACOLLECTION] Directory that contains movies and will identify the grid square as a data collection. 
* **movieFileName**: [MOVIE] The file name of the movie. 
* **micrographPath**: [MOVIE] Full path of a micrograph produced by instrument.
* **thumbnailMicrographPath**: [MOVIE] Full path of a thumbnail of the micrograph.
* **xmlMetaDataPath**: [MOVIE] Full path of a XML file containing movie metadata.
* **voltage**: [MOVIE] Microscope voltage in kV.
* **sphericalAberration**: [MOVIE]Spherical aberration in mm.
* **amplitudeContrast**: [MOVIE]Amplitude contrast.
* **magnification**: [MOVIE]Magnification.
* **scannedPixelSize**: [MOVIE]scanned pixel size in microns.
* **noImages**: [MOVIE] Number of frames in a movie.
* **dosePerImage**: [MOVIE] Dose per image in e/Å².


## addMotionCorrection

### Method Signature

```
public void addMotionCorrection(
			@WebParam(name = "proposal") String proposal,
			@WebParam(name = "movieDirectory") String movieDirectory,
			@WebParam(name = "alignedMicrographPath") String alignedMicrographPath,
			@WebParam(name = "correctedDoseMicrographPath") String correctedDoseMicrographPath,
			@WebParam(name = "thumbnailMicrographPath") String thumbnailMicrographPath,
			@WebParam(name = "globalShiftsPlotPath") String globalShiftsPlotPath,
			@WebParam(name = "logFilePath") String logFilePath			)
```

Fields:
* **proposal**: Proposal type and proposal number of the current experiment. For instance: mx415
* **movieDirectory**: Directory that contains movies and will identify the grid square as a data collection.
* **alignedMicrographPath**: Full path of a MRC file containing the micrograph.
* **correctedDoseMicrographPath**: Full path of a MRC file containing the micrograph corrected for dose.
* **thumbnailMicrographPath**: Full path of a PNG file containing thumbnail of micrograph.
* **globalShiftsPlotPath**: Full path of a PNG file containing plots of global shifts.
* **logFilePath**: Full path to the log file of motion correction.

## addCTF

### Method Signature

```
public void addCTF(
			@WebParam(name = "proposal") String proposal,
			@WebParam(name = "movieDirectory") String movieDirectory,
			@WebParam(name = "spectraImageThumbnailPath") String spectraImageThumbnailPath,
			@WebParam(name = "spectraImagePath") String spectraImagePath,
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
* **movieDirectory**: Directory that contains movies and will identify the grid square as a data collection.
* **spectraImageThumbnailPath**: Full path of a JPEG thumbnail of the spectra image.
* **spectraImagePath**: Full path to the MRC file of the spectra image.
* **defocusU**: Defocus U in Å.
* **defocusV**: Defocus V in Å.
* **crossCorrelationCoefficient**: The Cross Correlation Coefficient (CCC).
* **resolutionLimit**: Resolution limit in Å.
* **estimatedBfactor**: Estimated B factor in Å².
* **logFilePath**: full path to the log file of CTF estimation