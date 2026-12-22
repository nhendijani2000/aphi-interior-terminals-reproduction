REPRODUCTION PACKAGE: INTERIOR TERMINALS IN A-Φ FORMULATIONS

This repository distributes the reproduction package of

    N. Hendijani and R. Gholami, "Interior Terminals in A-Φ Formulations:
    Failure Mechanisms, Current Feeds and EMF Voltages," IEEE Journal on
    Multiscale and Multiphysics Computational Techniques
    (revised manuscript JMMCT-2026-10-0137).

The package is a file of release v1.2 (see "Releases" on this page):

    A-Phi_interior_terminals_reproduction_v1.2.zip   (1.32 GB)
    https://github.com/nhendijani2000/aphi-interior-terminals-reproduction/releases/tag/v1.2

It contains the A-Φ finite-element solver as Windows executables, the input
file of every run, the meshes the results were computed on and the reference
log of each run, in 25 case folders. Each folder has a run.bat; compare.bat
prints the results of a run beside the reference. The source code is not
included.


USE

1. Download the zip from the release and check it against SHA256SUMS.txt:

       certutil -hashfile A-Phi_interior_terminals_reproduction_v1.2.zip SHA256

2. Unzip it and open README.txt or README.pdf in reproduction_package\.

3. In a command prompt, go to a case folder and run

       .\run.bat <tag>            one row (.\run.bat alone runs all rows)
       .\run.bat <tag> fields     the same row, keeping its field files (.vtk)
       ..\compare.bat <tag>       your result beside the reference

Requirements: Windows 10 or 11, 64-bit. Memory and run time for each case are
in the package README.


TERMS OF USE

See LICENSE.txt. The executables may be run free of charge for non-commercial
research, teaching and peer review; the case files are licensed under
CC BY 4.0; the third-party components keep their own licences, which are in
the package's licenses\ folder.
