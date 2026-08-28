# Adverse-Effect
This project focuses on the analysis and reporting of Adverse Events (AEs) in clinical trial data. Adverse Event analysis is an important part of clinical trial reporting because it helps assess the safety and tolerability of an investigational product throughout the study.The project demonstrates how clinical safety data can be processed, analyzed

*================================================================================
SPECIFING LIBRARY
=================================================================================;

libname raw_d "/home/u64366545/SDTM CSA";
libname new '/home/u64366545/new';

*================================================================================
RAW AE DATASET
=================================================================================;
data ae1;
  length AEACNOTH $200.;
  set raw_d.ae;
	SITEID=site;
	STUDYID="XXX-YYY-103";
	USUBJID=catx("-", studyid, siteid, subjectid);
	DOMAIN="AE";
	AETERM=AETERM;
    AELLT=AETERM_LLT;
    AELLTCD=AETERM_LLTID;
    AEDECOD=AETERM_PT;
    AEPTCD=AETERM_PTID;
    AEHLT=AETERM_HLT;
    AEHLTCD=AETERM_HLTID;
    AEHLGT=AETERM_HLGT;
    AEHLGTCD=AETERM_HLGTID;
    AEBODSYS=AETERM_SOC;
    AEBDSYCD=AETERM_SOCID;
    AESOC=AETERM_SOC;
    AESOCCD=AETERM_SOCID;
    AESEV=AESEV;
    AESER=AESER;
    AEACN=AEACNOTH;
    AEREL=AEREL;
    AEPATT=upcase(AEFRQ);
    AEOUT=AEOUT;
    AETOXGR=AEGRISR;
    
    if findc(AEACNOT, ",") then AEACNOTH="MULTIPLE";
    else AEACNOTH=AEACNOT;
    
    if AESERCAT="Congenital anomaly/birth defect" then AESCONG="Y";
    else AESCONG="";
    
    if AESERCAT="Persistent or significant disability/incapacity" then AESDISAB="Y";
    else AESDISAB="";
    
    if AESERCAT="Death" then AESDTH="Y";
    else AESDTH="";
    
    if AESERCAT="Inpatient hospitalization or prolongation of existing hospitalization" then AESHOSP="Y";
    else AESHOSP="";
    
    if AESERCAT="Life Threatening" then AESLIFE="Y";
    else AESLIFE="";
    
    if AESERCAT="Other Medically Important Event" then AESMIE="Y";
    else AESMIE="";
    
    if AEACNOT="Concomitant medication" then AECONTRT="Y";
    else AECONTRT="";
    
    if not missing(AESTDAT) then AESTDTC=catx("T", put(AESTDAT,is8601da.), AESTTIM);
    else AESTDTC=AESTDAT_P;
    
    if not missing(AEENDAT) then AEENDTC=catx("T", put(AEENDAT,is8601da.), AEENTIM);
    else AEENDTC=AEENDAT_P;

run;


*================================================================================
STUDY DAY VARIABLE
=================================================================================;
proc sort data=new.dm (keep=USUBJID RFSTDTC RFENDTC) out=dm;
by USUBJID;
run;

proc sort data=ae1;
by USUBJID;
where AETERM ne "";
run;

data ae2;
merge ae1(in=a) dm(in=b);
by USUBJID;
if a and b;

RFSTDT=input(RFSTDTC, is8601da.);
RFENDT=input(RFENDTC, is8601da.);
AESTDT=input(AESTDTC, is8601da.);
AEENDT=input(AEENDTC, is8601da.);

/* STUDY START DAY VARIABLE */
if AESTDT ge RFSTDT then AESTDY=AESTDT-RFSTDT+1;
else AESTDY=AESTDT-RFSTDT;

/* STUDY END DAY VARIABLE */
if AEENDT ge RFSTDT then AEENDY=AEENDT-RFSTDT+1;
else AEENDY=AEENDT-RFSTDT;

*================================================================================
EPOCH -- derieved keeping reference start and end date of treatment.
=================================================================================;
if AESTDT ge RFSTDT and AESTDT le RFENDT then EPOCH = 'TREATMENT';
else if AESTDT le RFSTDT then EPOCH = 'SCREENING';
else if AESTDT ge RFENDT then EPOCH = 'FOLLOW-UP';

run;

*================================================================================
CREATING SEQUENCE VARIABLE
=================================================================================;
/* 1. sorting by key variable */
proc sort data=ae2;
by STUDYID USUBJID AETERM AESTDTC;
run;

/* 2. definig sequence */
data final;
set ae2;
by STUDYID USUBJID AETERM AESTDTC;
if first.USUBJID then AESEQ=1;
else AESEQ+1;
run;

*================================================================================
FINAL DATASET
=================================================================================;
data new.AE_NEW (label='ADVERSE EVENT');
retain STUDYID DOMAIN USUBJID AESEQ AETERM AELLT AELLTCD AEDECOD AEPTCD AEHLT AEHLTCD AEHLGT
       AEHLGTCD AEBODSYS AEBDSYCD AESOC AESOCCD	AESEV AESER AEACN AEACNOTH AEREL AEPATT AEOUT
       AESCONG AESDISAB AESDTH AESHOSP AESLIFE AESMIE AECONTRT AETOXGR EPOCH AESTDTC AEENDTC AESTDY AEENDY;
set final;
label STUDYID='Study Identifier'
      DOMAIN='Domain Abbreviation'
      USUBJID='Unique Subject Identifier'
      AESEQ="Sequence Number"
      AETERM="Reported Term for the Adverse Event"
      AELLT="Lowest Level Term"
      AELLTCD="Lowest Level Term Code"
      AEDECOD="Dictionary-Derived Term"
      AEPTCD="Preferred Term Code"
      AEHLT="High Level Term"
      AEHLTCD="High Level Term Code"
      AEHLGT="High Level Group Term"
      AEHLGTCD="High Level Group Term Code"
      AEBODSYS="Body System or Organ Class"
      AEBDSYCD="Body System or Organ Class Code"
      AESOC="Primary System Organ Class"
      AESOCCD="Primary System Organ Class Code"
      AESEV="Severity/Intensity"
      AESER="Serious Event"
      AEACN="Action Taken with Study Treatment"
      AEACNOTH="Other Action Taken"
      AEREL="Causality"
      AEPATT="Pattern of Adverse Event"
      AEOUT="Outcome of Adverse Event"
      AESCONG="Congenital Anomaly or Birth Defect"
      AESDISAB="Persist or Signif Disability/Incapacity"
      AESDTH="Results in Death"
      AESHOSP="Requires or Prolongs Hospitalization"
      AESLIFE="Is Life Threatening"
      AESMIE="Other Medically Important Serious Event"
      AECONTRT="Concomitant or Additional Trtmnt Given"
      AETOXGR="Standard Toxicity Grade"
      EPOCH="Epoch"
      AESTDTC="Start Date/Time of Adverse Event"
      AEENDTC="End Date/Time of Adverse Event"
      AESTDY="Study Day of Start of Adverse Event"
      AEENDY="Study Day of End of Adverse Event"
      ;
keep STUDYID DOMAIN USUBJID AESEQ AETERM AELLT AELLTCD AEDECOD AEPTCD AEHLT AEHLTCD AEHLGT
     AEHLGTCD AEBODSYS AEBDSYCD AESOC AESOCCD	AESEV AESER AEACN AEACNOTH AEREL AEPATT AEOUT
     AESCONG AESDISAB AESDTH AESHOSP AESLIFE AESMIE AECONTRT AETOXGR EPOCH AESTDTC AEENDTC AESTDY AEENDY;

run;

