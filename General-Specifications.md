## Definitions

1. #MobileApp refers to the app to be coded.
2. #ID is a unique string/number identifying the #MobileApp user. This #ID shall be totally anonymous. 
3. #ContagiosityStatus is the contagiosity status of the #MobileApp user.
4. #CodeReadingMobilApp is an app able to decode the QR Code and display authorization of the #MobileApp.
5. #ContagiousDatabase refers to centralized database(s) containing current contagious #ID only.
6. #CloseContactsIdsPhoneDatabase contains other #ID's of #MobileApp users that have been within a TBD relative distance of #MobileApp user during a TBD duration of time.
6. (regional parameter) refer to a parameter that may be changed by local authorities from a #BackofficeApp
7. TBC : To Be Confirmed
8. TBD : To Be Defined

## Specifications

1. The #MobileApp shall display a #ContagiosityStatus with a QR code. #ContagiosityStatus may be "unknown", "PCR tested negative" "contagious", "acquired immunity", "met contagious people" (regional parameters).

2. Each #MobileApp user shall have a unique anonymous identifier #ID. 
- 2.1. The #ID shall be strictly anonymous and shall no be related to a person outside of the #MobileApp user mobile phone in any case.
- 2.2. The #ID shall not be displayed and shall not be readible through the QR Code.

3. QR code may be readable by authorities and authorized persons (regional parameter) with a #CodeReadingMobilApp.

4. QR code :
- 4.1. shall regularly changes to guaranty authenticity, software and data integrity, last software update, refreshing of informations, normal operation of the #MobileApp and related exchanged data
- 4.2. integrate a technical status regarding previous point. 
- 4.3. Update frequency of the QR code is TBD (regional parameter) and shall be synchronized with the #CodeReadingMobilApp.

5. Only authorized persons (regional parameter) like doctors, may change the status using a secured procedure TBD. It could be done : 
- 5.1. directly on the #MobileApp mobile phone of the user. 
- 5.2. (TBC)(regional parameter) by remote process TBD respecting confidentiality (remote medical consultation). 
- 5.3. Any change of the #ContagiosityStatus on the user "MobileApp" concerning contagiosity shall update as soon as possible the #ContagiousDatabase (creation or deletion)

6. Regional rules may be applied based on _rough_ mobile phone location (e.g. radio base station identifier), including #ContagiosityStatus definitions and rules the #MobileApp user has to apply to for every status.

7. The #MobileApp shall store in the user mobile phone only a dedicated #CloseContactsIdsPhoneDatabase with other #ID's of #MobileApp users :
- 7.1. that have been within a TBD relative distance (regional parameter) of the #MobileApp user mobile phone 
- 7.2. (TBC) during at least a TBD duration (regional parameter)
- 7.3. keep those informations for a TBD duration regarding contagiosity period (regional parameter)
in a secured and confidential manner.  

8. The #MobileApp shall regularly get the data from the #ContagiousDatabase to reconcile with its #CloseContactsIdsPhoneDatabase in a secured and confidential manner. "Regularly" is TBD (may be after a certain amount of new contacts, after moves, within a maximum of TBD hours...) (regional parameter). The good functionning status of the reconciliation process shall be part of the QR Control and is TBD (may be last date/hour reconciliation).

9. In case of contagious matching within TBD days (regional parameter), the #MobileApp shall :
- 9.1. alerts the mobile user
- 9.2. gives customs regional instructions
- 9.3. turns #ContagiosityStatus to "met contagious people" (regional parameters) with some details (date, hour at least, precise or rough location is TBD with local phone data)
- 9.4. modifies QR code status accordingly

10. If immunity status of the #MobileApp user is established by an authorized medical authority (regional parameters) :
- 10.1 #ContagiosityStatus will be changed to "immunity acquired" (regional parameter) for a TBD duration (regional parameter as immunity duration is not yet clearly known)
- 10.2 #MobileApp of the user will suspend the reconciliation process with the #ContagiousDatabase
- 10.3 (TBC) optionaly (regional parameters) create a new entry in a "ImmunityDatabase" to help health authorities with figures (this database is not strictly necessary for the original purpose of the #MobileApp)
- 10.4. at the end of the immunity acquired duration it will turn automatically to #ContagiosityStatus "unknown" (regional parameter)

11. The exact content and format of the #ContagiousDatabase are TBD regarding european GPDR rules. They have to be precisely defined to allow exchange/regrouping of regional #ContagiousDatabase (moving user accross countries). 

12. The user may declare himself in "contagious" status. The mobile app will automatically declare its status as self declare contagious in the central database.

13. The #MobileApp and all related apps shall : 
- 13.1. be deployable in any languages (regional parameter) 
- 13.2. operates on a maximum of mobile phones types and brands (Android, IOS...). A list of compatibility shall be maintained. 
- 13.3. be updatable throw the air. The #MobileApp user shall be alerted to update and QR code technical status updated accordingly.
- 13.4. work with network outages and in area with bad or without communications for a certain duration.

14. (TBC) #MobileApp may integrates the #CodeReadingMobilApp reading function

15. (TBC) Several persons may subscribe on a single mobile phone (TBC an tricky)

16. (TBC) A person may use several phones (TBC and tricky)

17. (TBC) Regional Parameters (values, tracability, areas) shall be public.

18. Management of errors (no network connection, bad reconciliation etc...) is TBD.