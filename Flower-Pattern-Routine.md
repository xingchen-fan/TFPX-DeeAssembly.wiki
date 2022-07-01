The diamond doped epoxy is dispensed into the groves on the carbon fiber-foam Dee.

![image](https://user-images.githubusercontent.com/94870387/176593559-cfeaed9c-f9b0-4376-a806-985e96747a91.png)

The steps of the routine can be summarized in the roadmap.

![image](https://user-images.githubusercontent.com/94870387/176593715-0330a4eb-5964-4e12-ab06-c4b87fa71b54.png)

## Autofocus
The gantry camera moves in z position, either continuously or in steps, and take pictures to find the in-focus position which indirectly determine the z position of the surface in the absolute gantry coordinate. The image is Fourier transformed into the frequency domain. The mean value of a selected low frequency region is used to determine the focus position. Where there is a maximum of the mean, where is the in-focus position.

The autofocus is sensitive to the brightness of the image. **Make sure the brightness is adjusted to a workable level that shouldn't be changed throughout the procedure.**
A variation of the autofocus is used in the needletip finding step. **Make sure there is a black background behind the needletip**.

## Pattern recognition
Fiducials on the Dee help setting the location and orientation of the pattern. At least two fiducials are required. The fiducial is extracted from the background as a pattern through a specific visual process. A classifier is trained to identify the pattern and gives a score for a pattern candidate.
