# Platforms

This page is to share dram address mapping information of various platforms. 

##  Intel Xeon W3530, Crucial 4GB (part no: BLS4G3D1339DS1S00) DIMM x 1

    $ sudo ./detect-mc-mapping.sh
    Bit6: 293.31
    Bit7: 293.38
    Bit8: 294.12
    Bit9: 293.47
    Bit10: 293.42
    Bit11: 293.39
    Bit12: 780.64 
    Bit13: 783.43
    Bit14: 293.37
    Bit15: 293.51
    Bit16: 293.33
    Bit17: 293.53
    Bit18: 293.32
    Bit19: 785.48
    Bit20: 787.71

Inferred bank/channel bits: 12, 13, 19, 20

##  Intel Xeon E3-1230, 4GB DIMM x 1

    $ sudo ./detect-mc-mapping.sh
    Bit6: 347.57
    Bit7: 337.46
    Bit8: 335.15
    Bit9: 339.78
    Bit10: 344.88
    Bit11: 337.86
    Bit12: 337.51
    Bit13: 629.86 
    Bit14: 613.87 
    Bit15: 617.76 
    Bit16: 608.52 
    Bit17: 630.11 
    Bit18: 628.36 
    Bit19: 631.34 
    Bit20: 628.51 
    Bit21: 314.77
    Bit22: 315.19
    Bit23: 314.81
    Bit24: 309.67
    Bit25: 314.77
    Bit26: 315.27
    Bit27: 315.75
    Bit28: 315.51
    Bit29: 310.42

Inferred bank/channel bits: (13 XOR 17), (14 XOR 18), (15 XOR 19), and (16 XOR 20).
 
## Odroid U3

    $ sudo ./detect-mc-mapping.sh 
    Bit6: 262.16
    Bit7: 476.67
    Bit8: 264.15
    Bit9: 262.47
    Bit10: 264.78
    Bit11: 260.63
    Bit12: 263.43
    Bit13: 464.09
    Bit14: 463.86
    Bit15: 463.06
    Bit16: 245.24
    Bit17: 246.23
    Bit18: 248.47
    Bit19: 246.42
    Bit20: 246.78
    Bit21: 249.39
    Bit22: 247.70
    Bit23: 246.10


Inferred bank/channel bits: 7, 13, 14, 15


## Odroid XU+E

    $ sudo ./detect-mc-mapping.sh
    Bit6: 233.40
    Bit7: 312.34 
    Bit8: 225.84
    Bit9: 228.58
    Bit10: 228.57
    Bit11: 228.03
    Bit12: 228.30
    Bit13: 323.91
    Bit14: 326.17
    Bit15: 328.85
    Bit16: 217.41
    Bit17: 213.49
    Bit18: 214.36
    Bit19: 218.27
    Bit20: 217.89
    Bit21: 213.78
    Bit22: 216.16
    Bit23: 214.47

Inferred bank/channel bits: 7, 13, 14, 15

## Odroid XU4

    $ sudo ./detect-mc-mapping.sh
    Bit6: 224.75
    Bit7: 298.68
    Bit8: 231.80
    Bit9: 230.92
    Bit10: 231.63
    Bit11: 232.02
    Bit12: 234.32
    Bit13: 328.76
    Bit14: 325.96
    Bit15: 325.65
    Bit16: 301.31
    Bit17: 216.84
    Bit18: 217.11
    Bit19: 215.45
    Bit20: 217.65
    Bit21: 218.23
    Bit22: 216.67
    Bit23: 215.89

Inferred bank/channel bits: 7, 13, 14, 15, 16
