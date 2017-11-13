## Original files
https://github.com/radiasoft/elegant/tree/master/examples/alphaMagnet

## Sirepo simulation (make your own copy and start simulating!)
https://beta.sirepo.com/elegant#/source/nwZJDWHo

## Status of the example, as implemented in Sirepo for cloud computing
Failure to import SDDS particle file.
See [Sirepo issue #956](https://github.com/radiasoft/sirepo/issues/956)

## Explanatory notes
This is a simple example of optimizing a system by tracking a beam. We use a beam generated with the rf gun simulation program spiffe, for the APS thermionic rf gun.  We track through a drift space with an alpha magnet.  The alpha magnet strength and drift length are optimized to minimize the bunch length.

     compress.ele    elegant command file
     compress.lte    lattice file
     rfgunBeam.sdds  beam input file
     
     Example by M. Borland, APS.

## Running from the command line
If this example is not yet supported with a Sirepo GUI, or if you prefer to run `elegant` via the command line, then you can [find instructions on the main page of this wiki](https://github.com/radiasoft/elegant/wiki).

## Support
For assistance with using `elegant` via the Sirepo-based GUI, please [create a GitHub issue](https://github.com/radiasoft/sirepo/issues) by clicking on the green 'New issue' button.

If you have problems or questions that you do not want to address in a public forum, then please send us an email to support@radiasoft.net (but we do encourage public dialogue).

## Funding Acknowledgements
Support for the development and maintenance of 'elegant' is provided by the US Department of Energy, Office of Science, Office of Basic Energy Sciences, through it's support of Argonne National Laboratory and the Advanced Photon Source.

Sirepo development has been supported by the U.S. Department of Energy, Office of Science, under multiple awards.  The ‘elegant’ interface is supported by the Office of Basic Energy Sciences under Award Nos. DE-SC0006284 and  DE-SC0017161.
