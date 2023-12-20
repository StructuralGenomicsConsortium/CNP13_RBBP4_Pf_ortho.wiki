### Procedures

The recieved plasmids were turned to bacmids and were transfected into insect cells (Sf9 cells), as the virus need to be amplfied through P1 and P2 before test expression.

### Results

TestX showed the following on gel electrophoresis as the following were expressed using the mentioned tag and expression system

<a href="https://ibb.co/RNMZ000"><img src="https://i.ibb.co/DY6sCCC/TestX.png" alt="TestX" border="0"></a>
FL: Full length del: Truncated

The following essential _Pfal _WDR were highly expressed : PF3D7_0308600FL, PF3D7_0308600_del, PF3D7_0630500 and PF3D7_0816000


### The Issue
All the above carries the annotation (essential non mutable genes) However, **PF3D7_1329300**, **PF3D7_1433300**, **PF3D7_0110700** were our protein of interest as mentioned in details [Here](https://github.com/StructuralGenomicsConsortium/CNP13_RBBP4_Pf_ortho/wiki/The-Story-so-Far%3A-Suitable-_Pfal-_Orthologue) as they carry a Quinazoline derivative as a binder in their human orthologue. and none of those proteins were expressed.

### Suggestion

1 - Using the same constructs, but changing the His tag into another tag or flip the sequences from the BVES vector to a pET vector and try to express it in E. Coli
2 - Cloning the sequences from the focused 3 entries into pETM-11 vector for the expression in E. Coli with changing the restrictive enzymes to Ncol and Xhol with the mentioned protocol in [[Majeri-et al., 2020]](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7048900/)
3 - Finding a binding partner to co-express both proteins in condition it exists in a human orthologue

### Another try and Result (probably the final result)

<a href="https://ibb.co/94VPNgx"><img src="https://i.ibb.co/3FMK7dx/TestXX.png" alt="TestXX" border="0"></a>

Suggestion 1 was adopted at first, and 3 proteins each with 3 different tags in E. coli,   His-NusA tag,  His-MBP tag and a His tag.
The PF3D7_1433300 and PF3D7_0110700 with a His-NusA tag fused to the N-terminal showed some expression from the 3 ml culture.

### Next
Next week we can scale up to a couple of litres with these 2 and try purification. 