WSDL can be found on **/ispyb/ispyb-ws/ispybWS/ToolsForEMWebService?wsdl**

# Steps

1. addMovie
2. addMotionCorrection
3. addCFT
4. [[Link-name1|#addMovie]]

***

## addMovie

### Method Signature

```
public void addMovie(
			@WebParam(name = "proposal") String proposal,
			@WebParam(name = "sampleAcronym") String sampleAcronym,
			@WebParam(name = "imageDirectory") String imageDirectory,
			@WebParam(name = "jpeg") String jpeg,
			@WebParam(name = "mrc") String mrc,
			@WebParam(name = "xml") String xml
			)
```