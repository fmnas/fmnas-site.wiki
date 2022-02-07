Check logs with `journalctl -u sheltermanager3 -b`

After each step, log into ASM to update the database.

## Installing ASM 3.2.0 (2/27/13)
```shell
sudo apt install menu python2 python-pil python-pip python-minimal python-mysqldb mariadb-server
sudo mysql_secure_installation
sudo mysql
  CREATE DATABASE asm;
  CREATE USER 'asm'@'localhost' IDENTIFIED BY '<password>';
  GRANT ALL PRIVILEGES ON asm.* to 'asm'@'localhost';
  exit
mysql -u asm -p asm < asm-dump.sql
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_3.2.0_all.deb
sudo pip install Pillow==5.4.1 web.py==0.37
sed -i "s/import ExifTags/from PIL import ExifTags/;s/import Image/from PIL import Image/" /usr/lib/sheltermanager3/media.py
sudo sed -i "s/5000/80/" /etc/init.d/sheltermanager3
sudo systemctl daemon-reload
sudo service sheltermanager3 start
```

## Updating to ASM 3.2.1 (4/22/13)
```
sudo service sheltermanager3 stop
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_3.2.1_all.deb
sed -i "s/import ExifTags/from PIL import ExifTags/;s/import Image/from PIL import Image/" /usr/lib/sheltermanager3/media.py
sudo sed -i "s/5000/80/" /etc/init.d/sheltermanager3
sudo systemctl daemon-reload
sudo service sheltermanager3 start
```

Note that with this version you have to go to /login to login, otherwise you get an exception.

## Updating to ASM 3.2.2.1 (9/2/13)
```shell
sudo service sheltermanager3 stop
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_3.2.2.1_all.deb
sudo sed -i "s/5000/80/" /etc/init.d/sheltermanager3
sudo systemctl daemon-reload
sudo service sheltermanager3 start
```

## Updating to ASM 3.3.0 (12/17/13)
```shell
sudo service sheltermanager3 stop
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_3.3.0_all.deb
sudo sed -i "s/5000/80/" /etc/init.d/sheltermanager3
sudo systemctl daemon-reload
sudo service sheltermanager3 start
```

Note that with this version you have to go to /login to login, otherwise you get an exception.

## Updating to ASM 35 (12/8/14)
At this step, I ran into a MySQL error after the update on the live server but not locally. I'm not sure what the difference in the environments was; I got around this by dumping the ASM 3.3.0 db from the server, running the above steps on a fresh local Debian install, upgrading it to ASM 35, dumping the resulting database, and uploading the ASM 35 db to the server.

```shell
sudo service sheltermanager3 stop
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_35_all.deb
sudo sed -i "s/5000/80/" /etc/init.d/sheltermanager3
sudo systemctl daemon-reload
sudo service sheltermanager3 start
```

## Updating to ASM 36 (4/11/15)
```shell
sudo service sheltermanager3 stop
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_36_all.deb
sudo sed -i "s/5000/80/;s/nobody/root/" /etc/systemd/system/sheltermanager3.service
sudo systemctl daemon-reload
sudo pip install urllib3==1.18.1 requests==2.11.1
sudo service sheltermanager3 start
```

Note that with this version you have to go to /login to login, otherwise you get an exception.

## Updating to ASM 39 (10/7/16)
```shell
sudo service sheltermanager3 stop
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_39_all.deb
sudo sed -i "s/5000/80/;s/www-data/root/" /etc/systemd/system/sheltermanager3.service
sudo systemctl daemon-reload
sudo pip install web.py==0.38
sudo service sheltermanager3 start
```

## Updating to ASM 40 (2/2/18)
```shell
sudo service sheltermanager3 stop
sudo apt --fix-broken install
sudo apt install python-memcache python-psycopg2
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-imaging sheltermanager3_40_all.deb
sudo sed -i "s/5000/80/;s/www-data/root/" /etc/systemd/system/sheltermanager3.service
sudo systemctl daemon-reload
nano /usr/lib/sheltermanager3/sitedefs.py
sudo service sheltermanager3 restart
```

## Updating to ASM 42 (6/3/19)

```shell
sudo service sheltermanager3 stop
sudo apt --fix-broken install
sudo apt install memcached
sudo dpkg -i --ignore-depends=python-webpy --ignore-depends=python-pil sheltermanager3_42_all.deb
sudo sed -i "s/5000/80/;s/www-data/root/" /etc/systemd/system/sheltermanager3.service
sudo systemctl daemon-reload
nano /etc/asm3.conf
sudo service sheltermanager3 restart
```

## Updating to ASM 43 (4/6/20)

```shell
sudo service sheltermanager3 stop
sudo apt --fix-broken install
sudo apt install ./sheltermanager3_43_all.deb
sudo apt install apache2 libapache2-mod-wsgi-py3
cat <<EOF | sudo tee /etc/apache2/sites-available/asm3.conf
WSGIScriptAlias / /usr/lib/sheltermanager3/code.py/
Alias /static /usr/lib/sheltermanager3/static
<Directory /usr/lib/sheltermanager3>
    Require all granted
</Directory>
EOF
sudo nano /etc/asm3.conf
sudo a2ensite asm3
sudo systemctl daemon-reload
sudo service apache2 restart
```

## Updating to ASM 44 (4/8/21)
```shell
sudo apt install sheltermanager3
sudo sed -E -i 's_/asm3/?_/_' /etc/apache2/sites-available/asm3.conf
sudo nano /etc/asm3.conf # for real this time
sudo systemctl daemon-reload
sudo service apache2 restart
```

## Database schema cleanup
To get the database schema to be fully optimized and compatible with ASM 44:
```sql
ALTER TABLE accounts 
    DROP KEY accounts_Code,
    ADD KEY accounts_Code (Code),
    ADD KEY accounts_DonationTypeID (DonationTypeID),
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE accountsrole 
    DROP KEY accountsrole_AccountIDRoleID,
    ADD KEY accountsrole_AccountIDRoleID (AccountID,RoleID),
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE accountstrx 
    ADD KEY accountstrx_Cost (AnimalCostID), 
    ADD KEY accountstrx_Donation (OwnerDonationID),
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE additional 
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE additionalfield 
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE adoption 
    MODIFY COLUMN OwnerID int(11) DEFAULT NULL,
    MODIFY COLUMN RetailerID int(11) DEFAULT NULL,
    MODIFY COLUMN OriginalRetailerMovementId int(11) DEFAULT NULL,
    MODIFY COLUMN MovementType int(11) DEFAULT NULL,
    MODIFY COLUMN InsuranceNumber varchar(255) DEFAULT NULL,
    MODIFY COLUMN ReasonForReturn longtext DEFAULT NULL,
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    MODIFY COLUMN RecordVersion int(11) DEFAULT NULL,
    DROP KEY IX_AdoptionNo,
    DROP KEY IX_AdoptionAnimalID,
    DROP KEY IX_OwnerID,
    ADD UNIQUE KEY adoption_AdoptionNumber (AdoptionNumber),
    ADD KEY adoption_AnimalID (AnimalID),
    ADD KEY adoption_OwnerID (OwnerID),
    ADD KEY adoption_RetailerID (RetailerID),
    ADD KEY adoption_MovementDate (MovementDate),
    ADD KEY adoption_ReturnDate (ReturnDate),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE animal
    MODIFY COLUMN ActiveMovementType int(11) DEFAULT NULL,
    MODIFY COLUMN AnimalAge varchar(255) DEFAULT NULL,
    MODIFY COLUMN AnimalComments longtext DEFAULT NULL,
    MODIFY COLUMN Archived int(11) NOT NULL,
    MODIFY COLUMN CombiTested int(11) NOT NULL,
    MODIFY COLUMN CombiTestResult int(11) NOT NULL,
    MODIFY COLUMN Declawed int(11) NOT NULL,
    MODIFY COLUMN DiedOffShelter int(11) NOT NULL,
    MODIFY COLUMN DisplayLocation varchar(255) DEFAULT NULL,
    MODIFY COLUMN FLVResult int(11) NOT NULL,
    MODIFY COLUMN HasActiveReserve int(11) DEFAULT NULL,
    MODIFY COLUMN HealthProblems longtext DEFAULT NULL,
    MODIFY COLUMN HeartwormTested int(11) NOT NULL,
    MODIFY COLUMN HeartwormTestResult int(11) NOT NULL,
    MODIFY COLUMN HiddenAnimalDetails longtext DEFAULT NULL,
    MODIFY COLUMN Identichipped int(11) NOT NULL,
    MODIFY COLUMN IsDOA int(11) NOT NULL,
    MODIFY COLUMN IsGoodWithCats int(11) NOT NULL,
    MODIFY COLUMN IsGoodWithChildren int(11) NOT NULL,
    MODIFY COLUMN IsGoodWithDogs int(11) NOT NULL,
    MODIFY COLUMN IsHouseTrained int(11) NOT NULL,
    MODIFY COLUMN IsNotAvailableForAdoption int(11) NOT NULL,
    MODIFY COLUMN IsTransfer int(11) NOT NULL,
    MODIFY COLUMN Markings longtext DEFAULT NULL,
    MODIFY COLUMN Neutered int(11) NOT NULL,
    MODIFY COLUMN NonShelterAnimal int(11) NOT NULL,
    MODIFY COLUMN PTSReason longtext DEFAULT NULL,
    MODIFY COLUMN PutToSleep int(11) NOT NULL,
    MODIFY COLUMN RabiesTag varchar(255) DEFAULT NULL,
    MODIFY COLUMN ReasonForEntry longtext DEFAULT NULL,
    MODIFY COLUMN ReasonNO longtext DEFAULT NULL,
    MODIFY COLUMN Sex int(11) NOT NULL,
    MODIFY COLUMN Size int(11) NOT NULL,
    MODIFY COLUMN Tattoo int(11) NOT NULL,
    MODIFY COLUMN TimeOnShelter varchar(255) DEFAULT NULL,
    DROP KEY IX_AnimalShelterCode,
    DROP KEY IX_AnimalAnimalTypeID,
    DROP KEY IX_AnimalAnimalSpecies,
    DROP KEY IX_AnimalAnimalName,
    DROP KEY animal_ExtraIDs,
    ADD UNIQUE KEY animal_AnimalShelterCode (ShelterCode),
    ADD KEY animal_AnimalSpecies (SpeciesID),
    ADD KEY animal_ActiveMovementDate (ActiveMovementDate),
    ADD KEY animal_ActiveMovementID (ActiveMovementID),
    ADD KEY animal_ActiveMovementReturn (ActiveMovementReturn),
    ADD KEY animal_AnimalExtraIDs (ExtraIDs),
    ADD KEY animal_AnimalName (AnimalName),
    ADD KEY animal_Archived (Archived),
    ADD KEY animal_DateBroughtIn (DateBroughtIn),
    ADD KEY animal_LastChangedDate (LastChangedDate),
    ADD KEY animal_MostRecentEntryDate (MostRecentEntryDate),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE animalcontrol
    ADD KEY animalcontrol_AnimalID (AnimalID);
ALTER TABLE animalcost
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE animaldiet
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE animalfigures
    MODIFY COLUMN Code varchar(255) NOT NULL,
    MODIFY COLUMN Heading varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE animalfiguresannual
    MODIFY COLUMN GroupHeading varchar(255) NOT NULL,
    MODIFY COLUMN Heading varchar(255) NOT NULL,
    DROP KEY animalfiguresannual_ID,
    ADD PRIMARY KEY (ID),
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE animalfound
    MODIFY COLUMN DistFeat longtext NOT NULL,
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    ADD KEY animalfound_ReturnToOwnerDate (ReturnToOwnerDate),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE animallitter
    ADD COLUMN CreatedBy varchar(255) DEFAULT NULL,
    ADD COLUMN CreatedDate datetime DEFAULT NULL,
    ADD COLUMN LastChangedBy varchar(255) DEFAULT NULL,
    ADD COLUMN LastChangedDate datetime DEFAULT NULL,
    DROP KEY IX_ParentAnimalID,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE animallost
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    MODIFY COLUMN DistFeat longtext DEFAULT NULL,
    ADD KEY animallost_DateFound (DateFound),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE animalmedical
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    MODIFY COLUMN Dosage varchar(255) DEFAULT NULL,
    MODIFY COLUMN RecordVersion int(11) DEFAULT NULL,
    MODIFY COLUMN `Status` int(11) NOT NULL,
    MODIFY COLUMN TimingRule int(11) NOT NULL,
    MODIFY COLUMN TimingRuleFrequency int(11) NOT NULL,
    MODIFY COLUMN TimingRuleNoFrequencies int(11) NOT NULL,
    MODIFY COLUMN TotalNumberOfTreatments int(11) NOT NULL,
    MODIFY COLUMN TreatmentName varchar(255) NOT NULL,
    MODIFY COLUMN TreatmentRule int(11) NOT NULL,
    MODIFY COLUMN TreatmentsGiven int(11) NOT NULL,
    MODIFY COLUMN TreatmentsRemaining int(11) NOT NULL,
    DROP KEY IX_AnimalID,
    DROP KEY IX_MedicalProfileID,
    ADD KEY animalmedical_AnimalId (AnimalID),
    ADD KEY animalmedical_MedicalProfileID (MedicalProfileID),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE animalmedicaltreatment
    MODIFY COLUMN GivenBy varchar(255) NOT NULL,
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    DROP KEY IX_AnimalID,
    DROP KEY IX_AnimalMedicalID,
    DROP KEY IX_DateRequired,
    ADD KEY animalmedicaltreatment_AnimalID (AnimalID),
    ADD KEY animalmedicaltreatment_AnimalMedicalID (AnimalMedicalID),
    ADD KEY animalmedicaltreatment_DateRequired (DateRequired),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE animalname
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE animaltype
    MODIFY COLUMN AnimalType varchar(255) NOT NULL,
    MODIFY COLUMN AnimalDescription varchar(255) DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE animalvaccination
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    MODIFY COLUMN RecordVersion int(11) DEFAULT NULL,
    DROP KEY IX_AnimalAnimalVaccination,
    ADD KEY animalvaccination_AnimalID (AnimalID),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE animalwaitinglist
    DROP KEY animalwaitinglist_AnimalDescription,
    MODIFY COLUMN AnimalDescription longtext DEFAULT NULL,
    MODIFY COLUMN ReasonForWantingToPart longtext DEFAULT NULL,
    MODIFY COLUMN CanAffordDonation int(11) NOT NULL,
    MODIFY COLUMN Urgency int(11) NOT NULL,
    MODIFY COLUMN ReasonForRemoval longtext DEFAULT NULL,
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    DROP KEY IX_SpeciesID,
    DROP KEY IX_Urgency,
    DROP KEY IX_DatePutOnList,
    ADD KEY animalwaitinglist_SpeciesID (SpeciesID),
    ADD KEY animalwaitinglist_Urgency (Urgency),
    ADD KEY animalwaitinglist_DatePutOnList (DatePutOnList),
    ADD KEY `animalwaitinglist_AnimalDescription` (`AnimalDescription`(255)),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE audittrail
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE basecolour
    MODIFY COLUMN BaseColour varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE breed
    MODIFY COLUMN BreedName varchar(255) NOT NULL,
    MODIFY COLUMN BreedDescription varchar(255) DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE citationtype
    MODIFY COLUMN CitationDescription varchar(255) DEFAULT NULL;
ALTER TABLE `configuration`
    MODIFY COLUMN ItemValue longtext NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE costtype
    MODIFY COLUMN CostTypeName varchar(255) NOT NULL,
    MODIFY COLUMN CostTypeDescription varchar(255) DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE customreport
    MODIFY COLUMN Title varchar(255) NOT NULL,
    MODIFY COLUMN SQLCommand longtext NOT NULL,
    MODIFY COLUMN HTMLBody longtext NOT NULL,
    MODIFY COLUMN `Description` longtext DEFAULT NULL,
    MODIFY COLUMN Category varchar(255) NOT NULL,
    DROP KEY IX_Title,
    ADD KEY customreport_Title (Title),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE dbfs
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE deathreason
    MODIFY COLUMN ReasonName varchar(255) NOT NULL,
    MODIFY COLUMN ReasonDescription varchar(255) DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE diary
    MODIFY COLUMN LinkType int(11) NOT NULL,
    MODIFY COLUMN `Subject` longtext DEFAULT NULL,
    MODIFY COLUMN Note longtext DEFAULT NULL,
    MODIFY COLUMN RecordVersion int(11) DEFAULT NULL,
    DROP KEY IX_DiaryDiaryForName,
    ADD KEY diary_DiaryForName (DiaryForName),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE diarytaskdetail
    MODIFY COLUMN WhoFor varchar(255) NOT NULL,
    MODIFY COLUMN `Subject` longtext DEFAULT NULL,
    MODIFY COLUMN Note longtext DEFAULT NULL,
    MODIFY COLUMN RecordVersion int(11) DEFAULT NULL,
    DROP KEY IX_DiaryTaskHeadID,
    ADD KEY diarytaskdetail_DiaryTaskHeadID (DiaryTaskHeadID),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE diarytaskhead
    MODIFY COLUMN `Name` varchar(255) NOT NULL,
    MODIFY COLUMN RecordType int(11) NOT NULL,
    MODIFY COLUMN RecordVersion int(11) DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE diet
    MODIFY COLUMN DietName varchar(255) NOT NULL,
    MODIFY COLUMN DietDescription varchar(255) DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE donationpayment
    MODIFY COLUMN PaymentDescription varchar(255) DEFAULT NULL;
ALTER TABLE donationtype
    MODIFY COLUMN DonationName varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE entryreason
    MODIFY COLUMN ReasonName varchar(255) NOT NULL,
    MODIFY COLUMN ReasonDescription varchar(255) DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE incidentcompleted
    MODIFY COLUMN CompletedDescription varchar(255) DEFAULT NULL;
ALTER TABLE incidenttype
    MODIFY COLUMN IncidentDescription varchar(255) DEFAULT NULL;
ALTER TABLE internallocation
    MODIFY COLUMN LocationName varchar(255) NOT NULL,
    MODIFY COLUMN LocationDescription varchar(255) DEFAULT NULL,
    ADD PRIMARY KEY (ID),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE jurisdiction
    MODIFY COLUMN JurisdictionDescription varchar(255) DEFAULT NULL;
ALTER TABLE licencetype
    MODIFY COLUMN LicenceTypeDescription varchar(255) DEFAULT NULL;
ALTER TABLE lkanimalflags
    ADD PRIMARY KEY (ID);
ALTER TABLE lkcoattype
    MODIFY COLUMN CoatType varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE lkownerflags
    MODIFY COLUMN Flag varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE lksaccounttype
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE lksdiarylink
    MODIFY COLUMN ID int(11) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE lksdonationfreq
    MODIFY COLUMN Frequency varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE lksex
    MODIFY COLUMN ID int(11) NOT NULL,
    MODIFY COLUMN Sex varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE lksfieldlink
    MODIFY COLUMN LinkType varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE lksfieldtype
    MODIFY COLUMN FieldType varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE lksize
    MODIFY COLUMN ID int(11) NOT NULL,
    MODIFY COLUMN Size varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE lksloglink
    MODIFY COLUMN ID int(11) NOT NULL,
    MODIFY COLUMN LinkType varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE lksmedialink
    MODIFY COLUMN ID int(11) NOT NULL,
    MODIFY COLUMN LinkType varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE lksmediatype
    MODIFY COLUMN MediaType varchar(255) NOT NULL,
    DROP KEY lksmediatype_ID,
    ADD PRIMARY KEY (ID);
ALTER TABLE lksmovementtype
    MODIFY COLUMN ID int(11) NOT NULL,
    MODIFY COLUMN movementtype varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE lksposneg
    MODIFY COLUMN `Name` varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE lksyesno
    MODIFY COLUMN `Name` varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE lksynun
    MODIFY COLUMN `Name` varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE lkurgency
    MODIFY COLUMN ID int(11) NOT NULL,
    MODIFY COLUMN Urgency varchar(255) NOT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE log
    MODIFY COLUMN LinkType int(11) NOT NULL,
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    MODIFY COLUMN RecordVersion int(11) DEFAULT NULL,
    DROP KEY IX_LogTypeID,
    DROP KEY IX_LinkID,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE logtype
    MODIFY COLUMN LogTypeName varchar(255) NOT NULL,
    MODIFY COLUMN LogTypeDescription varchar(255) DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE media
    MODIFY COLUMN LinkTypeID int(11) NOT NULL,
    MODIFY COLUMN MediaNotes longtext DEFAULT NULL,
    MODIFY COLUMN WebsitePhoto int(11) NOT NULL,
    ADD KEY media_LinkID (LinkID),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
DROP TABLE medicalpayment;
DROP TABLE medicalpaymenttype;
ALTER TABLE medicalprofile
    MODIFY COLUMN ProfileName varchar(255) NOT NULL,
    MODIFY COLUMN TreatmentName varchar(255) NOT NULL,
    MODIFY COLUMN Dosage varchar(255) NOT NULL,
    MODIFY COLUMN TimingRule int(11) NOT NULL,
    MODIFY COLUMN TimingRuleFrequency int(11) NOT NULL,
    MODIFY COLUMN TimingRuleNoFrequencies int(11) NOT NULL,
    MODIFY COLUMN TreatmentRule int(11) NOT NULL,
    MODIFY COLUMN TotalNumberOfTreatments int(11) NOT NULL,
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    MODIFY COLUMN RecordVersion int(11) DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE messages
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE `owner`
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    MODIFY COLUMN EmailAddress varchar(255) DEFAULT NULL,
    MODIFY COLUMN HomeCheckAreas longtext DEFAULT NULL,
    MODIFY COLUMN HomeTelephone varchar(255) DEFAULT NULL,
    MODIFY COLUMN IDCheck int(11) DEFAULT NULL,
    MODIFY COLUMN IsACO int(11) DEFAULT NULL,
    MODIFY COLUMN IsBanned int(11) DEFAULT NULL,
    MODIFY COLUMN IsDonor int(11) DEFAULT NULL,
    MODIFY COLUMN IsFosterer int(11) DEFAULT NULL,
    MODIFY COLUMN IsHomeChecker int(11) DEFAULT NULL,
    MODIFY COLUMN IsMember int(11) DEFAULT NULL,
    MODIFY COLUMN IsRetailer int(11) DEFAULT NULL,
    MODIFY COLUMN IsShelter int(11) DEFAULT NULL,
    MODIFY COLUMN IsStaff int(11) DEFAULT NULL,
    MODIFY COLUMN IsVet int(11) DEFAULT NULL,
    MODIFY COLUMN IsVolunteer int(11) DEFAULT NULL,
    MODIFY COLUMN MatchActive int(11) DEFAULT NULL,
    MODIFY COLUMN MatchAgeFrom double DEFAULT NULL,
    MODIFY COLUMN MatchAgeTo double DEFAULT NULL,
    MODIFY COLUMN MatchGoodWithCats int(11) DEFAULT NULL,
    MODIFY COLUMN MatchGoodWithChildren int(11) DEFAULT NULL,
    MODIFY COLUMN MatchGoodWithDogs int(11) DEFAULT NULL,
    MODIFY COLUMN MatchHouseTrained int(11) DEFAULT NULL,
    MODIFY COLUMN MatchSex int(11) DEFAULT NULL,
    MODIFY COLUMN MatchSize int(11) NOT NULL,
    MODIFY COLUMN MatchSpecies int(11) DEFAULT NULL,
    MODIFY COLUMN MatchBreed int(11) DEFAULT NULL,
    MODIFY COLUMN MobileTelephone varchar(255) DEFAULT NULL,
    MODIFY COLUMN OwnerAddress varchar(255) DEFAULT NULL,
    MODIFY COLUMN OwnerCounty varchar(255) DEFAULT NULL,
    MODIFY COLUMN OwnerForeNames varchar(255) DEFAULT NULL,
    MODIFY COLUMN OwnerInitials varchar(255) DEFAULT NULL,
    MODIFY COLUMN OwnerName varchar(255) NOT NULL,
    MODIFY COLUMN OwnerPostcode varchar(255) DEFAULT NULL,
    MODIFY COLUMN OwnerSurname varchar(255) DEFAULT NULL,
    MODIFY COLUMN OwnerTitle varchar(255) DEFAULT NULL,
    MODIFY COLUMN OwnerTown varchar(255) DEFAULT NULL,
    MODIFY COLUMN RecordVersion int(11) DEFAULT NULL,
    MODIFY COLUMN WorkTelephone varchar(255) DEFAULT NULL,
    DROP KEY IX_OwnerOwnerName,
    ADD KEY owner_OwnerName (OwnerName),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE ownerdonation
    MODIFY COLUMN MovementID int(11) DEFAULT NULL,
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    DROP KEY IX_OwnerID,
    DROP KEY IX_Date,
    ADD KEY ownerdonation_OwnerID (OwnerID),
    ADD KEY ownerdonation_Date (`Date`),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE ownerinvestigation
    DROP KEY ownerinvestigation_ID,
    DROP KEY ownerinvestigation_Date,
    ADD PRIMARY KEY (ID),
    ADD KEY ownerinvestigation_OwnerID (OwnerID);
ALTER TABLE ownervoucher
    MODIFY COLUMN Comments longtext DEFAULT NULL,
    DROP KEY IX_OwnerID,
    DROP KEY IX_VoucherID,
    DROP KEY IX_DateExpired,
    ADD KEY ownervoucher_OwnerID (OwnerID),
    ADD KEY ownervoucher_VoucherID (VoucherID),
    ADD KEY ownervoucher_DateExpired (DateExpired),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE pickuplocation
    MODIFY COLUMN LocationDescription varchar(255) DEFAULT NULL;
ALTER TABLE primarykey
    DROP KEY IX_PrimaryKeyTableName,
    ADD KEY primarykey_TableName (TableName),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE reservationstatus
    ADD PRIMARY KEY (ID);
ALTER TABLE `role`
    CONVERT TO CHARACTER SET utf8mb4;
DROP TABLE sessions;
ALTER TABLE species
    MODIFY COLUMN SpeciesName varchar(255) NOT NULL,
    MODIFY COLUMN SpeciesDescription varchar(255) DEFAULT NULL,
    MODIFY COLUMN PetFinderSpecies varchar(255) DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE stocklevel
    DROP KEY stocklevel_ID,
    ADD PRIMARY KEY (ID);
ALTER TABLE stocklocation
    DROP KEY stocklocation_ID,
    ADD PRIMARY KEY (ID);
ALTER TABLE stockusage
    DROP KEY stockusage_ID,
    ADD PRIMARY KEY (ID);
ALTER TABLE stockusagetype
    DROP KEY stockusagetype_ID,
    ADD PRIMARY KEY (ID);
ALTER TABLE testresult
    MODIFY COLUMN ResultDescription varchar(255) DEFAULT NULL;
ALTER TABLE testtype
    MODIFY COLUMN TestDescription varchar(255) DEFAULT NULL;
ALTER TABLE transporttype
    MODIFY COLUMN TransportTypeDescription varchar(255) DEFAULT NULL,
    ADD PRIMARY KEY (ID);
ALTER TABLE traptype
    MODIFY COLUMN TrapTypeDescription varchar(255) DEFAULT NULL;
ALTER TABLE userrole
    CONVERT TO CHARACTER SET utf8mb4;
ALTER TABLE users
    MODIFY COLUMN RecordVersion int(11) DEFAULT NULL,
    MODIFY COLUMN SecurityMap longtext DEFAULT NULL,
    MODIFY COLUMN SuperUser int(11) NOT NULL,
    DROP KEY IX_UsersUserName,
    ADD KEY users_UserName (UserName),
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE vaccinationtype
    MODIFY COLUMN VaccinationType varchar(255) NOT NULL,
    MODIFY COLUMN VaccinationDescription varchar(255) DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
ALTER TABLE voucher
    MODIFY COLUMN VoucherName varchar(255) NOT NULL,
    MODIFY COLUMN VoucherDescription varchar(255) DEFAULT NULL,
    CONVERT TO CHARACTER SET utf8mb4,
    ENGINE=InnoDB;
```