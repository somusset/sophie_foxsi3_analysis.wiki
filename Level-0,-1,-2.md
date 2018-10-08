Please make sure to use the routines of the foxsi-science folder (not the ones in Calsoft)  
Define the formatter file name f (without the .dat) and the directory where to find it dir.  

## LEVEL 0

    data_lvl0_D0 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=0)  
    data_lvl0_D1 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=1)  
    data_lvl0_D2 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=2)  
    data_lvl0_D3 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=3)  
    data_lvl0_D4 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=4)  
    data_lvl0_D5 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=5)  
    data_lvl0_D6 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=6)  
    save, data_lvl0_D0, data_lvl0_D1, data_lvl0_D2, data_lvl0_D3, data_lvl0_D4, data_lvl0_D5, data_lvl0_D6, file = F+'_lvl0.sav'  

## LEVEL 1

### LEVEL 1 data with all events
    DATA_LVL1_D0 = FOXSI_LEVEL0_TO_LEVEL1(F+'_lvl0.sav', DETECTOR = 0, GROUND=1, only_hv=0)  
    DATA_LVL1_D2 = FOXSI_LEVEL0_TO_LEVEL1(F+'_lvl0.sav', DETECTOR = 2, GROUND=1, only_hv=0)  
    DATA_LVL1_D3 = FOXSI_LEVEL0_TO_LEVEL1(F+'_lvl0.sav', DETECTOR = 3, GROUND=1, /cdte, only_hv=0)   
    DATA_LVL1_D4 = FOXSI_LEVEL0_TO_LEVEL1(F+'_lvl0.sav', DETECTOR = 4, GROUND=1, only_hv=0)  
    DATA_LVL1_D5 = FOXSI_LEVEL0_TO_LEVEL1(F+'_lvl0.sav', DETECTOR = 5, GROUND=1, /cdte, only_hv=0)  
    DATA_LVL1_D6 = FOXSI_LEVEL0_TO_LEVEL1(F+'_lvl0.sav', DETECTOR = 6, GROUND=1, only_hv=0)  
    save, DATA_LVL1_D0, DATA_LVL1_D2, DATA_LVL1_D3, DATA_LVL1_D4, DATA_LVL1_D5, DATA_LVL1_D6, file=f+'_lvl1_allframes.sav'  

### LEVEL 1 data with only events with HV=200 V
    DATA_LVL1_D0 = FOXSI_LEVEL0_TO_LEVEL1(F+'_lvl0.sav', DETECTOR = 0, GROUND=1, only_hv=1)  
    DATA_LVL1_D2 = FOXSI_LEVEL0_TO_LEVEL1(F+'_lvl0.sav', DETECTOR = 2, GROUND=1, only_hv=1)  
    DATA_LVL1_D3 = FOXSI_LEVEL0_TO_LEVEL1(F+'_lvl0.sav', DETECTOR = 3, GROUND=1, /cdte, only_hv=1)  
    DATA_LVL1_D4 = FOXSI_LEVEL0_TO_LEVEL1(F+'_lvl0.sav', DETECTOR = 4, GROUND=1, only_hv=1)  
    DATA_LVL1_D5 = FOXSI_LEVEL0_TO_LEVEL1(F+'_lvl0.sav', DETECTOR = 5, GROUND=1, /cdte, only_hv=1)  
    DATA_LVL1_D6 = FOXSI_LEVEL0_TO_LEVEL1(F+'_lvl0.sav', DETECTOR = 6, GROUND=1, only_hv=1)  

    save, DATA_LVL1_D0, DATA_LVL1_D2, DATA_LVL1_D3, DATA_LVL1_D4, DATA_LVL1_D5, DATA_LVL1_D6, file=f+'_lvl1.sav'

## LEVEL 2

