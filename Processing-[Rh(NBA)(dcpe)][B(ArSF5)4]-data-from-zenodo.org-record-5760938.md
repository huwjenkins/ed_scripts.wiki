## Introduction

Here are some processing instructions for the datasets of the σ-Alkane Complex [Rh(NBA)(dcpe)][B(ArSF5)4] available [on zenodo](https://zenodo.org/record/5760938). This is `[1-NBA][S-BArF4].tar.xz`

For these notes I used DIALS 3 from the main branch on Linux. 

## Initial processing in P1. 

Run `process_datasets.py datasets.json` with the following `datasets.json`:

```
{"parameters":{
                "sample":"LD33E_h_P1",
                "njobs":2,
                "nproc":4,
                "spacegroup":null,
                "import":"goniometer.axes=1,0,0 distance=958.5 panel.pedestal=-64",
                "generate_mask":"untrusted.circle='1031 1023 50' untrusted.polygon='0 1010 600 1010 976 1004 988 998 986 1044 978 1041 650  1051 0 1051'",
                "search_beam":true,
                "find_spots":"d_min=0.9",
                "index":"detector.fix=distance",
                "refine":"detector.fix=distance",
                "integrate":""
               },
  "datasets":[
            {"template":"LD33E_h_grid3_xtal4/LD33E_h_grid3_xtal4_####.mrc", "grid":3, "xtal":4},
            {"template":"LD33E_h_grid3_xtal12/LD33E_h_grid3_xtal12_####.mrc", "grid":3, "xtal":12},
            {"template":"LD33E_h_grid4_xtal1/LD33E_h_grid4_xtal1_####.mrc", "grid":4, "xtal":1},
            {"template":"LD33E_h_grid4_xtal3/LD33E_h_grid4_xtal3_####.mrc", "grid":4, "xtal":3},
            {"template":"LD33E_h_grid4_xtal4/LD33E_h_grid4_xtal4_####.mrc", "grid":4, "xtal":4},
            {"template":"LD33E_h_grid4_xtal10/LD33E_h_grid4_xtal10_####.mrc", "grid":4, "xtal":10},
            {"template":"LD33E_h_grid4_xtal12/LD33E_h_grid4_xtal12_####.mrc", "grid":4,"xtal":12},
            {"template":"LD33E_h_grid4_xtal14/LD33E_h_grid4_xtal14_####.mrc", "grid":4,"xtal":14},
            {"template":"LD33E_h_grid4_xtal17/LD33E_h_grid4_xtal17_####.mrc", "grid":4,"xtal":17}
            ]
}
```

"LD33E_h" was an internal sample name. This will run process 2 datasets in parallel using 4 cores for each dataset in the steps in DIALS that can use multiple CPUs. You should adjust `njobs` and `ncores` for your workstation. 

You should see a couple of datasets index to a different triclinic cell:

```
grid3/xtal012: 13.650(12) 13.72(3) 20.212(3) 88.88(6) 89.03(4) 88.45(16)
grid3/xtal004: 13.65(4) 13.71(5) 20.294(7) 88.86(12) 88.53(9) 88.9(4)
grid4/xtal001: 13.424(19) 13.648(8) 20.3206(9) 88.603(15) 89.13(2) 88.05(10)
grid4/xtal003: 19.0497(12) 19.627(3) 20.2970(12) 91.767(10) 90.185(6) 89.623(8)
grid4/xtal004: 19.018(3) 19.35(3) 20.3192(13) 91.62(4) 90.028(11) 89.89(5)
grid4/xtal010: 13.62(3) 13.653(9) 20.246(19) 88.45(9) 88.92(14) 88.61(13)
grid4/xtal012: 13.5951(16) 13.5529(12) 20.310(2) 88.593(9) 88.575(15) 88.083(10)
grid4/xtal014: 13.52(3) 13.614(11) 20.253(3) 88.44(3) 89.22(5) 87.76(16)
grid4/xtal017: 13.6246(9) 13.89(4) 20.300(3) 88.50(7) 88.893(8) 88.57(4)
```

The triclinic cell with a ~ b ~ 13.5 and c ~ 20.3 can be reindexed -h-k,h-k,l to a centred monoclinic cell close to that of the starting NBD complex. 

If you look at the % of indexed reflections for each dataset they look reasonable:

```
Dataset       # indexed   # unindexed   % indexed
grid3/xtal004       153            39       79.7%
grid3/xtal012       351            24       93.6%
grid4/xtal001       680            88       88.5%
grid4/xtal003       851            22       97.5%
grid4/xtal004       724            27       96.4%
grid4/xtal010       453            37       92.4%
grid4/xtal012       585            52       91.8%
grid4/xtal014       467            69       87.1%
grid4/xtal017       611            96       86.4%
```

However, grid4/xtal003 and grid4/xtal004 indexed to a ~ 19, b ~ 19.5 c ~ 20.3 ɑ ~ 91.6 β ~ γ ~ 90, which can be reindexed -k,-h,-l to a primitive monoclinic cell, have a higher % of spots indexed. 

From processing many datasets of this sample we knew it was possible in some cases to change the solution chosen by `dials.index` by varying the image range. eg for grid4/xtal001

`dials.index optimised.expt strong.refl detector.fix=distance image_range=0,14` gives:

```
RMSDs by experiment:
+-------+--------+----------+----------+------------+
|   Exp |   Nref |   RMSD_X |   RMSD_Y |     RMSD_Z |
|    id |        |     (px) |     (px) |   (images) |
|-------+--------+----------+----------+------------|
|     0 |    541 |   0.3785 |  0.43921 |    0.26581 |
+-------+--------+----------+----------+------------+

Unit cell: 18.7906(8), 19.4567(7), 20.3216(6), 91.591(3), 89.713(5), 91.009(5)

+------------+-------------+---------------+-------------+
|   Imageset |   # indexed |   # unindexed | % indexed   |
|------------+-------------+---------------+-------------|
|          0 |         581 |            20 | 96.7%       |
+------------+-------------+---------------+-------------+
```

but `dials.index optimised.expt strong.refl detector.fix=distance image_range=0,15` gives:

```
RMSDs by experiment:
+-------+--------+----------+----------+------------+
|   Exp |   Nref |   RMSD_X |   RMSD_Y |     RMSD_Z |
|    id |        |     (px) |     (px) |   (images) |
|-------+--------+----------+----------+------------|
|     0 |    517 |   0.3874 |  0.44598 |    0.26799 |
+-------+--------+----------+----------+------------+

Unit cell: 13.6462(3), 13.4077(3), 20.3218(6), 89.056(4), 88.662(3), 88.026(2)

+------------+-------------+---------------+-------------+
|   Imageset |   # indexed |   # unindexed | % indexed   |
|------------+-------------+---------------+-------------|
|          0 |         554 |            81 | 87.2%       |
+------------+-------------+---------------+-------------+
```

## Processing in P2.

To try to get all datasets indexed to match grid4/xtal003 and grid4/xtal004 we can supply rough unit cell parameters (a=19.5, b=19, c=20.5 β=91.5) and P2 space group to `dials.index` by changing the top of `datasets.json` to:

```
{"parameters":{
               "sample":"LD33E_h",
               "njobs":2,
               "nproc":4,
               "spacegroup":"P2",
               "import":"goniometer.axes=1,0,0 distance=958.5 panel.pedestal=-64",
               "generate_mask":"untrusted.circle='1031 1023 50' untrusted.polygon='0 1010 600 1010 976 1004 988 998 986 1044 978 1041 650 1051 0 1051'",
               "search_beam":true,
               "find_spots":"d_min=0.9",
               "index":"detector.fix=distance unit_cell=19.5,19,20.5,90,91.5,90",
               "refine":"detector.fix=distance",
               "integrate":""
 },
```

Now you should get:
```
grid3/xtal012 19.48(2) 19.0749(17) 20.1989(15) 90.0 91.10(2) 90.0
grid3/xtal004 19.528(3) 19.05(8) 20.285(4) 90.0 91.877(13) 90.0
grid4/xtal001 19.5098(12) 19.34(2) 20.3218(8) 90.0 91.693(4) 90.0
grid4/xtal003 19.491(6) 19.0206(18) 20.2728(9) 90.0 91.409(11) 90.0
grid4/xtal004 19.437(19) 19.0208(13) 20.3123(9) 90.0 88.35(2) 90.0
grid4/xtal010 19.5239(14) 19.140(11) 20.283(4) 90.0 91.909(11) 90.0
grid4/xtal012 19.5013(14) 18.827(10) 20.3142(18) 90.0 91.934(7) 90.0
grid4/xtal014 19.5773(19) 18.99(2) 20.2739(18) 90.0 91.778(7) 90.0
grid4/xtal017 19.531(5) 19.008(6) 20.2879(13) 90.0 91.558(10) 90.0
```

Now apart from grid3/xtal004 > 90% of reflections are indexed for all datasets and > 95% for most:
```
Dataset       # indexed   # unindexed   % indexed
grid3/xtal004       154            38       80.2%
grid3/xtal012       362            13       96.5%
grid4/xtal001       744            24       96.9%
grid4/xtal003       851            22       97.5%
grid4/xtal004       724            27       96.4%
grid4/xtal010       473            17       96.5%
grid4/xtal012       612            25       96.1%
grid4/xtal014       494            42       92.2%
grid4/xtal017       664            43       93.9%
```

grid4/xtal004 can be reindexed -h,-k,l so β>90:

`dials.reindex integrated.{expt,refl} change_of_basis_op=-h,-k,l`

Then the files can be scaled together with:

`dials.scale grid3/xtal0{04,12}/integrated.{expt,refl} grid4/xtal0{01,03,10,12,14,17}/integrated.{expt,refl} grid4/xtal004/reindexed.{expt,refl} intensity_choice=profile min_Ih=1 d_min=0.95`

At this point you can do the joint cell refinement mentioned in the SI - see [here](https://github.com/huwjenkins/ed_unit_cell/wiki/Joint-refinement-from-biotin-data-(https:--zenodo.org-record-4895412)) for some notes.

### Joint cell refinement

`dials.filter_reflections scaled.refl flag_expression="scaled&integrated_prf"`

`dials.refine scaled.expt filtered.refl output.experiments=joint_refined.expt output.reflections=joint_refined.refl detector.fix_list=Tau2,Tau3 scan_varying=false max_iterations=10`

`dials.two_theta_refine joint_refined.{expt,refl}`

gives:

```
Unit cell: 19.5339(11), 19.0160(14), 20.3007(9), 90.0, 91.727(5), 90.0
```

At this point I guess you _should_ re-do scaling supplying this cell as `best_unit_cell` so the resolution bins in the report are based on these cell parameters. If you report the statistics in the CIF from SHELXL this isn't required.

`dials.scale grid3/xtal0{04,12}/integrated.{expt,refl} grid4/xtal0{01,03,10,12,14,17}/integrated.{expt,refl} grid4/xtal004/reindexed.{expt,refl} intensity_choice=profile min_Ih=1 d_min=0.95 best_unit_cell=19.5339,19.0160,20.3007,90,91.727,90`

Export to SHELX format with:

`dials.export refined_cell.expt scaled.refl format=shelx shelx.hklout=LD33E_h.hkl shelx.ins=LD33E_h.ins` and edit `LD33E_h.ins` to add SFAC/UNIT etc:

```
TITL 3 in P2
CELL  0.02508  19.5339  19.0160  20.3007   90.000   91.727   90.000
ZERR    2.000   0.0011   0.0014   0.0009    0.000    0.005    0.000
LATT -1
SYMM -X,Y,-Z
SFAC C H B F P S Rh
UNIT 0
HKLF 4
END
```

and solve with SHELXT `shelxt LD33E_h -m500 -y`

for me the _a.res in P2(1)/n had all but 1 F in 2 of the SF5 groups placed.


