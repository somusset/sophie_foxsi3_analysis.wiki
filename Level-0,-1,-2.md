Please make sure to use the routines of the foxsi-science folder (not the ones in Calsoft)  
Define the formatter file name f (without the .dat) and the directory where to find it dir.  

## LEVEL 0

### From GSE file

    data_lvl0_D0 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=0)  
    data_lvl0_D1 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=1)  
    data_lvl0_D2 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=2)  
    data_lvl0_D3 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=3)  
    data_lvl0_D4 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=4)  
    data_lvl0_D5 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=5)  
    data_lvl0_D6 = FORMATTER_DATA_TO_LEVEL0(dir+f+'.dat', DETECTOR=6)  
    save, data_lvl0_D0, data_lvl0_D1, data_lvl0_D2, data_lvl0_D3, data_lvl0_D4, data_lvl0_D5, data_lvl0_D6, file = F+'_lvl0.sav'  

### From WSMR .log file

    filename = '36_325_Glesener_FLIGHT_HOT_TM2.log'   
    data_lvl0_D0 = wsmr_data_to_level0( filename, det=0 )   
    data_lvl0_D2 = wsmr_data_to_level0( filename, det=2 )   
    data_lvl0_D3 = wsmr_data_to_level0( filename, det=3 )   
    data_lvl0_D4 = wsmr_data_to_level0( filename, det=4 )   
    data_lvl0_D5 = wsmr_data_to_level0( filename, det=5 )   
    data_lvl0_D6 = wsmr_data_to_level0( filename, det=6 )   
    save, data_lvl0_D0, data_lvl0_D2, data_lvl0_D3, data_lvl0_D4, data_lvl0_D5, data_lvl0_d6, file = 'foxsi_level0_data.sav'

Message I got in the IDL terminal:

    Sorry, but util\ is not a valid directory name, and cannot be  
    added into the IDL path.  
      Creating data structure.  
      Filling in header info.  
      Filling in ADC values.  
        ASIC        0  
        ASIC        1  
        ASIC        2  
        ASIC        3  
      Identifying hits.  
      Getting housekeeping data.  
      File is flight data.  Flagging post-launch events.  
      Deleting zero frames.  
      Checking data and flagging abnormalities.  
      Done!  

## LEVEL 1

For the level1 data, we calculate the payload coordinates: the (x,y) coordinates of the counts are in arcseconds, and the image is rotated to have the solar north on top. I modified the procedure to take into account the geometry of the FOXSI3 CdTe.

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

### LEVEL 1 with LEVEL 0 created from .log file on Dec 6 2018

     filename = 'foxsi_level0_data.sav'  
     data_lvl1_D0 = foxsi_level0_to_level1( filename, det=0, /ground, year=2018 )  
     data_lvl1_D2 = foxsi_level0_to_level1( filename, det=2, /ground, year=2018 )  
     data_lvl1_D4 = foxsi_level0_to_level1( filename, det=4, /ground, year=2018 )  
     data_lvl1_D6 = foxsi_level0_to_level1( filename, det=6, /ground, year=2018 )  
     data_lvl1_D5 = foxsi_level0_to_level1( filename, det=5, /cdte, /ground, year=2018 )  
     data_lvl1_D3 = foxsi_level0_to_level1( filename, det=3, /cdte, /ground, year=2018 )    
     save, data_lvl1_d0, data_lvl1_d2, data_lvl1_d3, data_lvl1_d4, data_lvl1_d5, data_lvl1_d6, filename='foxsi_level1_data_ground.sav'  

Message in IDL terminal:

    % RESTORE: Portable (XDR) SAVE/RESTORE file.  
    % RESTORE: Save file written by SMusset@DESKTOP-2FN0GSE, Thu Dec 06 15:12:18 2018.  
    % RESTORE: IDL version 8.3 (Win32, x86_64).  
    % RESTORE: Restored variable: DATA_LVL0_D0.  
    % RESTORE: Restored variable: DATA_LVL0_D2.  
    % RESTORE: Restored variable: DATA_LVL0_D3.  
    % RESTORE: Restored variable: DATA_LVL0_D4.  
    % RESTORE: Restored variable: DATA_LVL0_D5.  
    % RESTORE: Restored variable: DATA_LVL0_D6.  
      Creating data structure.  
      Calculating livetime…  
      Checking data and flagging abnormalities.  
      Done!  


## LEVEL 2

Note that the calibration files for the CdTe are PRELIMINARY and will not work in particular for spectroscopy on the platinium side

### from GSE file

    FILE0 = f+'_lvl0.sav'  
    FILE1 = f+'_lvl1.sav'  
    cal0 = science_dir+'calibration_data\peaks_det105.sav'  
    cal2 = science_dir+'calibration_data\peaks_det106.sav'  
    cal4 = science_dir+'calibration_data\peaks_det102.sav'  
    cal6 = science_dir+'calibration_data\peaks_det101.sav'  
    cal3 = science_dir+'calibration_data\peaks_fe_3am_cdte_fec7_ht70_lt10.sav'  
    cal5 = science_dir+'calibration_data\peaks_fe_3am_cdte_fec9_Al-side.sav'  
    data_lvl2_D3 = foxsi_level1_to_level2( file0, file1, det=3, calib=cal3, year=2018, ground=1 )  
    data_lvl2_D5 = foxsi_level1_to_level2( file0, file1, det=5, calib=cal5, year=2018, ground=1 )  
    data_lvl2_D0 = foxsi_level1_to_level2( file0, file1, det=0, calib=cal0, year=2018, ground=1 )  
    data_lvl2_D2 = foxsi_level1_to_level2( file0, file1, det=2, calib=cal2, year=2018, ground=1 )  
    data_lvl2_D4 = foxsi_level1_to_level2( file0, file1, det=4, calib=cal4, year=2018, ground=1 )  
    data_lvl2_D6 = foxsi_level1_to_level2( file0, file1, det=6, calib=cal6, year=2018, ground=1 )  

    save, data_lvl2_D0, data_lvl2_D2, data_lvl2_D3, data_lvl2_D4, data_lvl2_D5, data_lvl2_D6, file=f+'_lvl2_si_ground.sav'

Note that in those files, the tag `wsmr_time` is set to 0. I added an approximate time by doing the following for all detector level2 data:

    data_lvl2_D0.wsmr_time = 2.*data_lvl2_D0.frame_counter /1000. + 48617.74 ; in seconds

Then I save those in the file `data_180907_111001_lvl2_preliminary_nopointing.sav`.

### from .log file

    file0 = 'foxsi_level0_data.sav'  
    file1 = 'foxsi_level1_data_ground.sav'  
    science_dir='C:...\foxsi-science-fork\'  
    cal0 = science_dir+'calibration_data\peaks_det105.sav'    
    cal2 = science_dir+'calibration_data\peaks_det106.sav'  
    cal4 = science_dir+'calibration_data\peaks_det102.sav'  
    cal6 = science_dir+'calibration_data\peaks_det101.sav'  
    cal3 = science_dir+'calibration_data\peaks_fe_3am_cdte_fec7_ht70_lt10.sav'  
    cal5 = science_dir+'calibration_data\peaks_fe_3am_cdte_fec9_Al-side.sav'  
    data_lvl2_D0 = foxsi_level1_to_level2( file0, file1, det=0, calib=cal0, /ground, year=2018)  
    data_lvl2_D2 = foxsi_level1_to_level2( file0, file1, det=2, calib=cal2, /ground, year=2018)  
    data_lvl2_D4 = foxsi_level1_to_level2( file0, file1, det=4, calib=cal4, /ground, year=2018)  
    data_lvl2_D6 = foxsi_level1_to_level2( file0, file1, det=6, calib=cal6, /ground, year=2018)  
    data_lvl2_D5 = foxsi_level1_to_level2( file0, file1, det=5, /cdte, calib=cal5, /ground, year=2018)  
    data_lvl2_D3 = foxsi_level1_to_level2( file0, file1, det=3, /cdte, calib=cal3, /ground, year=2018)  
    save, data_lvl2_D0, data_lvl2_D2, data_lvl2_D3, data_lvl2_D4, data_lvl2_D5, data_lvl2_D6, filename='foxsi_level2_data_ground.sav'  

Message in the IDL terminal:

    % RESTORE: Portable (XDR) SAVE/RESTORE file.  
    % RESTORE: Save file written by SMusset@DESKTOP-2FN0GSE, Thu Dec 06 15:12:18 2018.  
    % RESTORE: IDL version 8.3 (Win32, x86_64).  
    % RESTORE: Restored variable: DATA_LVL0_D0.  
    % RESTORE: Restored variable: DATA_LVL0_D2.  
    % RESTORE: Restored variable: DATA_LVL0_D3.  
    % RESTORE: Restored variable: DATA_LVL0_D4.  
    % RESTORE: Restored variable: DATA_LVL0_D5.  
    % RESTORE: Restored variable: DATA_LVL0_D6.  
    % RESTORE: Portable (XDR) SAVE/RESTORE file.  
    % RESTORE: Save file written by SMusset@DESKTOP-2FN0GSE, Thu Dec 06 15:18:08 2018.  
    % RESTORE: IDL version 8.3 (Win32, x86_64).  
    % RESTORE: Restored variable: DATA_LVL1_D0.  
    % RESTORE: Restored variable: DATA_LVL1_D2.  
    % RESTORE: Restored variable: DATA_LVL1_D3.  
    % RESTORE: Restored variable: DATA_LVL1_D4.  
    % RESTORE: Restored variable: DATA_LVL1_D5.  
    % RESTORE: Restored variable: DATA_LVL1_D6.  
      Creating data structure.  
    Calibrating event             0 /          628  
      Done!  
    % Program caused arithmetic error: Floating illegal operand  
