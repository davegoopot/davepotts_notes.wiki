	1. Implement each separately deliverable component in a solution
	2. The development solution must be unmanaged
	3. Pipeline to export the unmanaged solution into git
	4. To build from git is the steps of
		a. Create a clean build CDS environment
		b. Import the solution from git into the build environment
		c. Export the solution as managed from the build environment
		d. Publish the exported managed solution as the pipeline artifact
	5. The release takes the managed solution and deploys to a dev environment
    6. The only things deployed to SIT, UAT, PDUAT, and Production are managed solutions

See [The Microsoft Build 2020 presentation where this is laid out](https://mybuild.microsoft.com/sessions/0cd53db8-0688-4e4f-9926-cd4a56c12070?source=sessions).

[[202005261713 Software development related ideas]]